# Design "Nearby Friends" — System Design Interview Guide (Staff Level)

> Tài liệu luyện phỏng vấn Big Tech. Code minh họa bằng **Java**. Diagram theo phong cách ByteByteGo.
> Đọc theo thứ tự, hoặc nhảy tới phần deep-dive khi cần.

---

## 📑 Mục lục

| # | Nội dung | # | Nội dung |
|---|---|---|---|
| 1 | [Clarifying Questions](#1-clarifying-questions) | 13 | [Database & Storage Choices](#13-database--storage-choices) |
| 2 | [Functional Requirements](#2-functional-requirements) | 14 | [Privacy & Security](#14-privacy--security) |
| 3 | [Non-Functional Requirements](#3-non-functional-requirements) | 15 | [Mobile Client Considerations](#15-mobile-client-considerations) |
| 4 | [Scale Estimation](#4-scale-estimation) | 16 | [Scaling Strategy](#16-scaling-strategy) |
| 5 | [API Design](#5-api-design) | 17 | [Consistency Model](#17-consistency-model) |
| 6 | [Data Model](#6-data-model) | 18 | [Failure Scenarios](#18-failure-scenarios) |
| 7 | [High-Level Architecture](#7-high-level-architecture) | 19 | [Observability Metrics](#19-observability-metrics) |
| 8 | [Location Update Flow](#8-location-update-flow) | 20 | [Notification Extension](#20-notification-extension) |
| 9 | [Nearby Friends Query Flow](#9-nearby-friends-query-flow) | 21 | [Final Architecture](#21-final-recommended-architecture) |
| 10 | [Geospatial Indexing Deep Dive](#10-geospatial-indexing-deep-dive) | 22 | [Trình bày trong 45 phút](#22-cách-trình-bày-trong-45-phút) |
| 11 | [Haversine](#11-tính-khoảng-cách-bằng-haversine) | 23 | [Follow-up Questions](#23-common-follow-up-questions) |
| 12 | [Cache Strategy](#12-cache-strategy) | — | — |

---

## 🎯 Insight cốt lõi (đọc trước tiên)

```
        ❌ SAI LẦM PHỔ BIẾN                    ✅ TƯ DUY ĐÚNG
   ┌───────────────────────────┐        ┌───────────────────────────┐
   │ "Nearby" → nghĩ ngay tới  │        │ Chỉ tìm trong BẠN BÈ      │
   │  geospatial index         │        │  (~400 người đã biết)     │
   │  → Quadtree/Geohash/S2    │  ───▶  │                           │
   │  → Design như Yelp        │        │ → Đây là bài toán          │
   │                           │        │   REAL-TIME FANOUT        │
   │ ⚠ Bê nhầm template        │        │   (pub/sub), KHÔNG phải   │
   │                           │        │   geospatial SEARCH       │
   └───────────────────────────┘        └───────────────────────────┘

   Geospatial index cần khi: search trong hàng TRIỆU người LẠ.
   Nearby Friends cần khi:   fanout tới hàng TRĂM người ĐÃ BIẾT.
```

Nói được điều này trong 5 phút đầu = tách bạn khỏi 80% candidate.

---

## 1. Clarifying Questions

Mỗi câu hỏi phải có **mục đích thiết kế**, không hỏi cho có.

| Câu hỏi | Giả định chốt | Ảnh hưởng tới design |
|---|---|---|
| "Nearby" là bao xa? | 5 miles (~8km), configurable | Quyết định độ chính xác index cần thiết |
| Chỉ bạn bè hay cả người lạ? | **Chỉ bạn bè** | ⭐ Câu quan trọng nhất — bỏ được geospatial index khỏi hot path |
| Real-time đến mức nào? | Update mỗi ~30s là đủ | Quyết định QPS & lựa chọn WebSocket |
| Số bạn bè trung bình? | 400 (outlier: 5.000+) | Quyết định fanout factor |
| Có lưu location history? | Có, nhưng off hot path | Cần Cassandra + Kafka |
| User offline thì sao? | Biến mất sau 10 phút | → TTL trên Redis, không cần cron job |
| Scale? | 1B users, 100M DAU, 10M concurrent | Toàn bộ estimation |
| Mobile-first? | iOS + Android | Battery là ràng buộc thật |
| Có cần notification? | Phase 2 (mục 20) | Cần Kafka để mở rộng consumer |

**Mẹo interview:** hỏi 5–7 câu là đủ, đừng hỏi 15 câu. Interviewer đánh giá *chất lượng* câu hỏi, không phải số lượng.

---

## 2. Functional Requirements

```
  ┌─────────────────────────────────────────────────────────┐
  │  IN SCOPE                                               │
  ├─────────────────────────────────────────────────────────┤
  │  FR1  Hiển thị bạn bè trong bán kính R + khoảng cách    │
  │       + timestamp cập nhật cuối                         │
  │  FR2  Cập nhật gần real-time khi bạn bè di chuyển       │
  │  FR3  Bật/tắt location sharing (global + per-friend)    │
  │  FR4  Loại bạn bè inactive > 10 phút khỏi danh sách     │
  │  FR5  [P2] Push notification khi bạn thân vào bán kính  │
  ├─────────────────────────────────────────────────────────┤
  │  OUT OF SCOPE (nói rõ để giới hạn scope!)               │
  ├─────────────────────────────────────────────────────────┤
  │  ✗ Tìm người lạ gần đó (Tinder-like)                    │
  │  ✗ Friend management (đã có service riêng)              │
  │  ✗ Chat / messaging                                     │
  │  ✗ Route / navigation                                   │
  └─────────────────────────────────────────────────────────┘
```

---

## 3. Non-Functional Requirements

| NFR | Mục tiêu | Lý do / Trade-off |
|---|---|---|
| **Latency** | p99 ≤ 2–3s từ publish → client nhận | Domain cho phép; không cần <100ms |
| **Availability** | 99.9%, chọn **AP** trong CAP | Mất 1 update không sao — 30s sau có update mới |
| **Consistency** | Eventual, LWW theo timestamp | Không có "correct answer" tuyệt đối cho vị trí |
| **Scalability** | 10M concurrent WS, 334K writes/s, 13.4M fanout/s | Bottleneck nằm ở fanout |
| **Privacy** | First-class requirement | Location = dữ liệu nhạy cảm nhất; GDPR/CCPA |
| **Battery** | < 5%/giờ khi active | Ràng buộc thật của mobile |
| **Durability** | Location hiện tại: KHÔNG cần bền<br>History: cần bền | Cache mất → tự hồi trong 30s |

**Câu nói ghi điểm:** *"Em cố ý chọn availability over consistency vì bản chất domain: vị trí luôn stale ngay khi được ghi. Cố gắng đạt strong consistency ở đây là over-engineering."*

---

## 4. Scale Estimation

### 4.1 Bảng tính (viết trước mặt interviewer)

```
┌────────────────────────────────────────────────────────────────┐
│  INPUT                                                         │
│  DAU                        = 100,000,000                      │
│  Concurrent ratio           = 10%                              │
│  Location update interval   = 30s                              │
│  Avg friends                = 400                              │
│  Friends online tại 1 thời điểm = 10% × 400 = 40               │
└────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────┐
│  DERIVED                                                       │
│                                                                │
│  Concurrent users  = 100M × 10%      = 10,000,000              │
│                                                                │
│  Location write QPS = 10M / 30s      = 333,333  ≈ 334K/s   ①  │
│                                                                │
│  Fanout messages/s  = 334K × 40      = 13,333,320 ≈ 13.4M/s ②  │
│                                        ▲                       │
│                                        └── ⚠ BOTTLENECK THẬT  │
└────────────────────────────────────────────────────────────────┘
```

### 4.2 Storage

```
LOCATION CACHE (Redis)
  1 entry = user_id(8B) + lat(8B) + lng(8B) + ts(8B) + overhead(~68B) ≈ 100B
  10M concurrent × 100B                    ≈ 1 GB
  → Nhỏ! Nhưng shard vì QPS chứ không vì dung lượng.

PUB/SUB SUBSCRIPTION TABLE (Redis Cluster)
  100M channels × 40 online subscribers × ~20B/pointer
                                           ≈ 80–200 GB
  → Bắt buộc cluster, không thể 1 node.

LOCATION HISTORY (Cassandra)
  Active 30 phút/ngày → 60 updates/user/ngày
  100M × 60 × 100B                         ≈ 600 GB/ngày
  × 365                                    ≈ 220 TB/năm
  → Write-heavy, append-only → Cassandra là lựa chọn tự nhiên.

WEBSOCKET SERVERS
  ~100K connections/server (Linux tuned, epoll, Netty)
  10M / 100K                               = 100 servers
  + headroom 2x cho rolling deploy & spike = 200 servers
```

### 4.3 Bandwidth

```
Inbound:   334K msg/s × ~200B (JSON + WS frame) ≈ 67 MB/s   ≈ 0.5 Gbps
Outbound:  13.4M msg/s × ~150B                  ≈ 2 GB/s    ≈ 16 Gbps
           ▲ nhưng phần lớn bị FILTER tại WS server, chỉ ~10-20%
             thực sự xuống client (bạn bè trong bán kính)
           → thực tế xuống client ≈ 2-3 Gbps
```

**Kết luận trình bày:** *"334K writes/s là chuyện nhỏ — một cụm Redis 10 shard làm được. Con số định hình kiến trúc là 13.4M fanout messages/s."*

---

## 5. API Design

### 5.1 Vì sao WebSocket, không phải HTTP Polling?

```
   HTTP POLLING (30s)                    WEBSOCKET
  ┌──────────┐   ┌──────┐              ┌──────────┐   ┌──────┐
  │ Client   │   │Server│              │ Client   │   │Server│
  └────┬─────┘   └──┬───┘              └────┬─────┘   └──┬───┘
       │ TCP+TLS    │                       │ handshake  │
       ├───────────▶│  ~3 RTT               ├───────────▶│ 1 lần duy nhất
       │ GET nearby │                       │            │
       ├───────────▶│                       │  update    │
       │◀───────────┤  (thường KHÔNG đổi)   ├───────────▶│
       │ ...30s...  │                       │            │
       ├───────────▶│  lặp lại toàn bộ      │◀───────────┤ PUSH ngay khi
       │            │                       │            │ bạn bè di chuyển
       │            │                       │◀───────────┤
                                             
  ⏱ Latency TB = 15s (interval/2)      ⏱ Latency = ~1-2s
  📉 Lãng phí: đa số response rỗng     📈 Chỉ gửi khi có thay đổi
  🔋 Tốn pin vì handshake lặp lại      🔋 Tiết kiệm hơn (1 conn)
  ✅ Đơn giản, stateless               ⚠ Stateful → khó deploy/scale
```

**Chốt:** WebSocket cho hot path, HTTP REST cho settings (cold path). Giữ HTTP fallback (long-poll) cho mạng chặn WS.

### 5.2 WebSocket Protocol

```jsonc
// ─── Client → Server ───────────────────────────────────
// 1. Gửi vị trí (mỗi 30s)
{ "type": "location_update",
  "lat": 21.0285, "lng": 105.8542,
  "accuracy_m": 12, "ts": 1722400000123 }

// 2. Subscribe động (khi kết bạn mới giữa phiên)
{ "type": "subscribe",   "friend_ids": ["u_999"] }
{ "type": "unsubscribe", "friend_ids": ["u_777"] }

// 3. Heartbeat
{ "type": "ping", "ts": 1722400030000 }

// ─── Server → Client ───────────────────────────────────
// 4. Snapshot ngay sau khi connect
{ "type": "friends_snapshot",
  "friends": [
    { "friend_id":"u_789", "lat":21.03, "lng":105.85,
      "distance_m":1240, "ts":1722399995000 }
  ],
  "server_ts": 1722400000500 }

// 5. Update lẻ (push khi bạn bè di chuyển)
{ "type": "friend_location",
  "friend_id":"u_789", "lat":21.031, "lng":105.851,
  "distance_m": 980, "ts": 1722400030000 }

// 6. Bạn bè rời khỏi bán kính / offline
{ "type": "friend_out_of_range", "friend_id": "u_789" }
```

### 5.3 REST API (cold path)

```
POST   /v1/settings/location-sharing            { "enabled": true }
PUT    /v1/settings/location-sharing/friends/{friendId}
                                                { "visible": false }
GET    /v1/settings/location-sharing            → current config
GET    /v1/friends/nearby?radius_m=8000         → fallback khi không có WS
DELETE /v1/location-history                     → GDPR right-to-be-forgotten
```

### 5.4 Java — WebSocket Handler (Netty-style, production-shaped)

```java
@Component
@RequiredArgsConstructor
public class NearbyFriendsWsHandler extends TextWebSocketHandler {

    private final LocationCacheService locationCache;   // Redis
    private final FriendService        friendService;   // Redis + MySQL
    private final LocationPublisher    publisher;       // Redis Pub/Sub
    private final LocationHistorySink  historySink;     // Kafka
    private final SessionRegistry      sessions;        // in-memory map
    private final ObjectMapper         mapper;

    private static final int RADIUS_METERS = 8_000;

    @Override
    public void afterConnectionEstablished(WebSocketSession session) throws Exception {
        long userId = AuthContext.userIdOf(session);
        sessions.register(userId, session);

        // 1. Lấy danh sách bạn bè (đã lọc theo privacy settings ở SERVER)
        List<Long> visibleFriends = friendService.visibleFriendIdsOf(userId);

        // 2. Subscribe channel của TẤT CẢ bạn bè — kể cả người đang ở xa,
        //    vì họ có thể đi vào bán kính bất cứ lúc nào.
        publisher.subscribeAll(userId, visibleFriends);

        // 3. Trả snapshot ngay (không thể bắt user chờ 30s)
        sendSnapshot(session, userId, visibleFriends);
    }

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message)
            throws Exception {
        ClientEvent evt = mapper.readValue(message.getPayload(), ClientEvent.class);
        long userId = AuthContext.userIdOf(session);

        switch (evt.type()) {
            case LOCATION_UPDATE -> onLocationUpdate(userId, (LocationUpdate) evt);
            case SUBSCRIBE       -> publisher.subscribeAll(userId, evt.friendIds());
            case UNSUBSCRIBE     -> publisher.unsubscribeAll(userId, evt.friendIds());
            case PING            -> session.sendMessage(PONG);
        }
    }

    private void onLocationUpdate(long userId, LocationUpdate u) {
        // Sanity check chống spoofing (xem mục 14)
        if (!LocationValidator.isPlausible(userId, u)) return;

        Location loc = new Location(u.lat(), u.lng(), u.ts());

        // (a) Ghi cache — TTL 600s là cơ chế offline-detection
        locationCache.put(userId, loc);              // SET ... EX 600

        // (b) Ghi history bất đồng bộ qua Kafka (KHÔNG block hot path)
        historySink.emitAsync(userId, loc);

        // (c) Fanout tới bạn bè đang online
        publisher.publish(userId, loc);              // PUBLISH channel:{userId}
    }

    private void sendSnapshot(WebSocketSession session, long userId, List<Long> friends)
            throws IOException {
        Location me = locationCache.get(userId).orElse(null);
        if (me == null) return;   // chưa có vị trí của chính mình

        // Batch MGET — 1 round-trip cho 400 bạn thay vì 400 round-trip
        Map<Long, Location> friendLocs = locationCache.multiGet(friends);

        List<FriendLocation> inRange = friendLocs.entrySet().stream()
            .map(e -> {
                double d = GeoUtils.haversineMeters(
                        me.lat(), me.lng(), e.getValue().lat(), e.getValue().lng());
                return new FriendLocation(e.getKey(), e.getValue(), d);
            })
            .filter(f -> f.distanceMeters() <= RADIUS_METERS)
            .sorted(Comparator.comparingDouble(FriendLocation::distanceMeters))
            .toList();

        session.sendMessage(new TextMessage(
                mapper.writeValueAsString(new FriendsSnapshot(inRange))));
    }

    @Override
    public void afterConnectionClosed(WebSocketSession session, CloseStatus status) {
        long userId = AuthContext.userIdOf(session);
        sessions.unregister(userId);
        publisher.unsubscribeAllOf(userId);   // giải phóng subscription
    }
}
```

---

## 6. Data Model

### 6.1 Sơ đồ tổng thể dữ liệu

```
┌──────────────────────────────────────────────────────────────────────┐
│                      DỮ LIỆU NÓNG (hot, ephemeral)                   │
├──────────────────────────────────────────────────────────────────────┤
│  Redis — Location Cache                                              │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ KEY    : loc:{user_id}                                         │  │
│  │ VALUE  : {"lat":21.0285,"lng":105.8542,"ts":1722400000123}     │  │
│  │ TTL    : 600s  ◀── chính là cơ chế "offline detection" ⭐       │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  Redis — Friends Cache                                               │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ KEY    : friends:{user_id}   TYPE: SET   TTL: 6h               │  │
│  │ VALUE  : {u_101, u_102, ...}  (đã lọc privacy)                 │  │
│  └────────────────────────────────────────────────────────────────┘  │
├──────────────────────────────────────────────────────────────────────┤
│                     DỮ LIỆU LẠNH (cold, durable)                     │
├──────────────────────────────────────────────────────────────────────┤
│  Cassandra — location_history      │  MySQL sharded — friendship,    │
│  (append-only, 600GB/ngày)         │  user_settings                  │
└──────────────────────────────────────────────────────────────────────┘
```

### 6.2 Cassandra schema

```sql
-- Partition theo (user_id, bucket_ngày) để tránh wide partition với power user
CREATE TABLE location_history (
    user_id     bigint,
    day_bucket  date,          -- ví dụ '2026-07-31'
    ts          timestamp,
    lat         double,
    lng         double,
    accuracy_m  int,
    PRIMARY KEY ((user_id, day_bucket), ts)
) WITH CLUSTERING ORDER BY (ts DESC)
  AND default_time_to_live = 7776000;   -- 90 ngày, phục vụ retention policy
```

**Vì sao partition key = (user_id, day_bucket)?**
- Mọi write của 1 user trong 1 ngày → 1 partition → ghi tuần tự, cực nhanh (LSM-tree).
- Đọc "lịch sử hôm nay của user X" = 1 partition read.
- `day_bucket` tránh partition phình vô hạn theo thời gian (giới hạn khuyến nghị ~100MB/partition).
- GDPR delete-by-user = xóa theo partition prefix, không cần full scan.

### 6.3 MySQL — friendship & settings

```sql
-- Shard theo user_id. Lưu 2 chiều để tra cứu O(1) cả hai hướng.
CREATE TABLE friendship (
    user_id     BIGINT NOT NULL,
    friend_id   BIGINT NOT NULL,
    created_at  TIMESTAMP NOT NULL,
    PRIMARY KEY (user_id, friend_id),
    KEY idx_friend (friend_id)
) ENGINE=InnoDB;

CREATE TABLE location_sharing_settings (
    user_id           BIGINT PRIMARY KEY,
    globally_enabled  BOOLEAN NOT NULL DEFAULT FALSE,  -- ⭐ opt-in, mặc định TẮT
    ghost_mode_until  TIMESTAMP NULL,
    precision_level   TINYINT NOT NULL DEFAULT 0       -- 0=exact, 1=fuzzy ~1km
);

CREATE TABLE location_sharing_exceptions (
    user_id    BIGINT NOT NULL,
    friend_id  BIGINT NOT NULL,
    visible    BOOLEAN NOT NULL,        -- override per-friend
    PRIMARY KEY (user_id, friend_id)
);
```

### 6.4 Java — Domain model & Redis service

```java
public record Location(double lat, double lng, long ts) {}

public record FriendLocation(long friendId, Location location, double distanceMeters) {}

@Service
@RequiredArgsConstructor
public class LocationCacheService {

    private static final Duration TTL = Duration.ofMinutes(10);
    private final StringRedisTemplate redis;
    private final ObjectMapper mapper;

    private static String key(long userId) { return "loc:" + userId; }

    public void put(long userId, Location loc) {
        redis.opsForValue().set(key(userId), serialize(loc), TTL);
    }

    public Optional<Location> get(long userId) {
        return Optional.ofNullable(redis.opsForValue().get(key(userId)))
                       .map(this::deserialize);
    }

    /**
     * Batch fetch. QUAN TRỌNG: dùng MGET thay vì loop GET.
     * 400 bạn bè: 400 round-trip (~40ms) → 1 round-trip (~1ms).
     * Trên Redis Cluster, MGET không cross-slot được → dùng pipeline theo slot.
     */
    public Map<Long, Location> multiGet(List<Long> userIds) {
        List<String> keys = userIds.stream().map(LocationCacheService::key).toList();
        List<String> values = redis.opsForValue().multiGet(keys);

        Map<Long, Location> result = new HashMap<>();
        for (int i = 0; i < userIds.size(); i++) {
            String v = values.get(i);
            if (v != null) {                    // null = TTL đã hết = offline
                result.put(userIds.get(i), deserialize(v));
            }
        }
        return result;
    }

    private String serialize(Location l) { /* Jackson */ }
    private Location deserialize(String s) { /* Jackson */ }
}
```

---

## 7. High-Level Architecture

```
                          ┌─────────────────────────────────────────┐
                          │            MOBILE CLIENTS               │
                          │   ┌──────┐  ┌──────┐  ┌──────┐          │
                          │   │ iOS  │  │Androi│  │ Web  │  10M     │
                          │   └──┬───┘  └──┬───┘  └──┬───┘  concurrent
                          └──────┼─────────┼─────────┼──────────────┘
                                 │         │         │
                    ┌────────────┴─────────┴─────────┴────────────┐
                    │   L4 LOAD BALANCER (sticky / consistent hash)│
                    │   + TLS termination + rate limit             │
                    └────────────┬────────────────────┬────────────┘
                                 │ WebSocket          │ HTTPS
                                 ▼                    ▼
    ┌────────────────────────────────────────┐   ┌──────────────────────┐
    │      WEBSOCKET TIER (stateful)         │   │   API SERVERS        │
    │  ┌──────┐ ┌──────┐        ┌──────┐     │   │   (stateless)        │
    │  │ WS-1 │ │ WS-2 │  ...   │WS-200│     │   │ settings, privacy,   │
    │  │ 100K │ │ 100K │        │ 100K │     │   │ REST fallback        │
    │  │ conn │ │ conn │        │ conn │     │   └───────┬──────────────┘
    │  └──┬───┘ └──┬───┘        └──┬───┘     │           │
    │     │        │               │         │           ▼
    │     │  • giữ connection      │         │   ┌──────────────────┐
    │     │  • giữ subscription    │         │   │ MySQL (sharded)  │
    │     │  • tính Haversine ⭐    │         │   │ friendship,      │
    │     │  • filter theo bán kính│         │   │ user settings    │
    └─────┼────────┼───────────────┼─────────┘   └──────────────────┘
          │        │               │                     ▲
     ┌────┴────────┴───────────────┴────┐                │ cache-aside
     │            │                     │                │
     ▼            ▼                     ▼                │
┌──────────┐ ┌──────────────────┐ ┌──────────┐    ┌──────┴───────┐
│ LOCATION │ │ REDIS PUB/SUB    │ │  KAFKA   │    │FRIENDS CACHE │
│  CACHE   │ │ CLUSTER          │ │          │    │   (Redis)    │
│ (Redis   │ │                  │ │ topic:   │    └──────────────┘
│  sharded)│ │ channel:{userId} │ │ location │
│          │ │ shard by hash    │ │ -updates │
│ TTL 600s │ │ 80-200GB         │ │          │
│ ~1GB     │ │ 13.4M msg/s ⚠    │ │ 334K/s   │
└──────────┘ └──────────────────┘ └────┬─────┘
                                       │ fan-out consumers
                        ┌──────────────┼──────────────┐
                        ▼              ▼              ▼
                  ┌──────────┐  ┌───────────┐  ┌──────────────┐
                  │CASSANDRA │  │ GEOFENCE  │  │  ML / ANALYTICS│
                  │ history  │  │ SERVICE   │  │   PIPELINE   │
                  │ 220TB/yr │  │ (mục 20)  │  │              │
                  └──────────┘  └─────┬─────┘  └──────────────┘
                                      ▼
                              ┌───────────────┐
                              │ NOTIFICATION  │
                              │ APNs / FCM    │
                              └───────────────┘
```

### 7.1 Lý do chọn từng component

| Component | Vì sao chọn | Phương án loại & lý do |
|---|---|---|
| **WebSocket tier** | Cần server→client push; giữ 1 conn tiết kiệm pin | ✗ Long polling: latency = interval/2, tốn handshake<br>✗ SSE: chỉ 1 chiều, vẫn cần HTTP cho upstream |
| **Redis Pub/Sub** | Fanout in-memory, channel rỗng gần như free, at-most-once đủ dùng | ✗ Kafka cho fanout: 100M topic là bất khả thi<br>✗ RabbitMQ: routing table quá nặng ở scale này |
| **Redis (location)** | 334K QPS in-memory, TTL native | ✗ MySQL/Postgres: 334K UPDATE/s → chết vì WAL & index rebalance |
| **Kafka** | Decouple + buffer + multi-consumer (history, geofence, ML) | ✗ Ghi thẳng Cassandra: hot path phụ thuộc DB, spike sẽ đổ |
| **Cassandra** | LSM-tree nuốt write tốt, linear scale, không cần join | ✗ MySQL: 334K writes/s → sharding hell<br>✗ S3: không query theo user+time hiệu quả |
| **MySQL** | Friendship cần quan hệ + transaction khi kết bạn | ✓ Có thể thay bằng graph DB nếu cần traversal sâu |

**Câu chốt ghi điểm:** *"Nếu toàn bộ Redis location cache bị mất, hệ thống tự phục hồi hoàn toàn trong 30 giây vì mọi client sẽ publish lại. Chính đặc tính này cho phép em dám dùng in-memory store làm source of truth cho vị trí hiện tại."*

---

## 8. Location Update Flow

```
 ┌────────┐                                              ByteByteGo-style
 │ Alice  │                                              numbered flow
 │ 📱     │
 └───┬────┘
     │ ❶ WS frame: {"type":"location_update","lat":21.03,"lng":105.85}
     │    (mỗi 30s, hoặc khi significant-location-change)
     ▼
 ┌─────────────────────────────────────────────────┐
 │              WEBSOCKET SERVER (WS-7)            │
 │                                                 │
 │  ❷ Validate: rate limit + sanity (tốc độ hợp lý)│
 │                                                 │
 │  ❸ Ba việc SONG SONG (không chờ nhau):          │
 └──────┬──────────────┬──────────────┬────────────┘
        │              │              │
   ❸a   ▼         ❸b   ▼         ❸c   ▼
 ┌────────────┐  ┌──────────┐  ┌────────────────────┐
 │  REDIS     │  │  KAFKA   │  │  REDIS PUB/SUB     │
 │  SET       │  │  (async, │  │  PUBLISH           │
 │  loc:alice │  │  fire&   │  │  channel:alice     │
 │  EX 600    │  │  forget) │  │  {lat,lng,ts}      │
 └────────────┘  └────┬─────┘  └─────────┬──────────┘
   (cho snapshot)     │                  │
                      ▼                  │ ❹ fanout tới MỌI WS server
                ┌───────────┐            │    có subscriber của channel
                │ CASSANDRA │            │
                │  history  │            ▼
                └───────────┘   ┌────────────────────────────────┐
                                │  WS-3      WS-12      WS-88    │
                                │  (Bob)     (Carol)    (Dave)   │
                                └────┬──────────┬──────────┬─────┘
                                     │          │          │
                          ❺ Tại MỖI WS server, với TỪNG subscriber:
                             ┌────────────────────────────────────┐
                             │ myLoc = cache.get(subscriberId)    │
                             │ d = haversine(myLoc, aliceLoc)     │
                             │                                    │
                             │   d ≤ 8km ? ──YES──▶ push xuống    │
                             │      │                  client     │
                             │      └──NO───▶ DROP (im lặng)      │
                             └────────────────────────────────────┘
                                     │          │          │
                                     ▼          ▼          ✗ Dave ở xa
                                 ┌──────┐  ┌──────┐          → drop
                                 │ Bob  │  │Carol │
                                 │ 📱   │  │ 📱   │
                                 └──────┘  └──────┘
                                   ❻ hiển thị marker di chuyển
```

### 8.1 Điểm tinh tế cần nói ra

> **Filter theo khoảng cách xảy ra SAU fanout, tại WS server** — không phải trước.
> Ta trả giá 13.4M internal messages/s để đổi lấy kiến trúc cực đơn giản.
> Chấp nhận được vì: message chỉ ~40B, và toàn bộ đi trong datacenter network (không tốn tiền egress).
> Nếu muốn tối ưu → xem mục 16 (subscribe theo vùng địa lý thô).

### 8.2 Java — Publisher & Subscriber

```java
@Service
@RequiredArgsConstructor
public class LocationPublisher {

    private final RedisClusterConnection redis;
    private final SessionRegistry sessions;
    private final LocationCacheService locationCache;
    private final ObjectMapper mapper;

    private static final double RADIUS_M = 8_000;

    private static String channel(long userId) { return "ch:" + userId; }

    /** Gọi mỗi khi user gửi location update. Không block. */
    public void publish(long publisherId, Location loc) {
        byte[] payload = encode(publisherId, loc);
        redis.async().publish(channel(publisherId).getBytes(), payload);
    }

    /** Đăng ký nhận vị trí của toàn bộ bạn bè (kể cả người đang ở xa). */
    public void subscribeAll(long subscriberId, Collection<Long> friendIds) {
        byte[][] channels = friendIds.stream()
                .map(id -> channel(id).getBytes())
                .toArray(byte[][]::new);
        redis.subscribe(channels);
        sessions.trackSubscriptions(subscriberId, friendIds);
    }

    /**
     * Callback khi Pub/Sub đẩy message về.
     * Chạy trên event-loop thread → PHẢI non-blocking, không I/O đồng bộ.
     */
    public void onMessage(byte[] channelBytes, byte[] payload) {
        LocationEvent evt = decode(payload);
        long publisherId = evt.userId();

        // Ai trên server NÀY đang subscribe publisher này?
        for (long subscriberId : sessions.subscribersOf(publisherId)) {

            // Vị trí của subscriber đã được cache LOCAL trong process
            // → tránh gọi Redis 13.4M lần/s (cực kỳ quan trọng!)
            Location myLoc = sessions.lastKnownLocation(subscriberId);
            if (myLoc == null) continue;

            // ❶ Bounding-box pre-filter: loại 90%+ trường hợp bằng phép so sánh rẻ
            if (!GeoUtils.withinBoundingBox(myLoc, evt.location(), RADIUS_M)) {
                notifyOutOfRangeIfNeeded(subscriberId, publisherId);
                continue;
            }

            // ❷ Chỉ những cặp lọt bounding box mới tính Haversine (có lượng giác)
            double d = GeoUtils.haversineMeters(
                    myLoc.lat(), myLoc.lng(),
                    evt.location().lat(), evt.location().lng());

            if (d <= RADIUS_M) {
                sessions.sendAsync(subscriberId,
                        new FriendLocationMsg(publisherId, evt.location(), d));
            } else {
                notifyOutOfRangeIfNeeded(subscriberId, publisherId);
            }
        }
    }
}
```

**Lưu ý performance chí mạng:** `sessions.lastKnownLocation()` đọc từ **in-process map**, không gọi Redis. Nếu mỗi message fanout đều gọi Redis để lấy vị trí subscriber → 13.4M Redis GET/s → sập. Đây là loại chi tiết mà interviewer Staff-level rất muốn nghe.

---

## 9. Nearby Friends Query Flow

```
 ┌────────┐  ❶ Mở app → WebSocket handshake (JWT trong header)
 │ Alice  │─────────────────────────────────────────────┐
 │  📱    │                                             │
 └────────┘                                             ▼
                                    ┌──────────────────────────────────┐
                                    │       WEBSOCKET SERVER           │
                                    └──────────────┬───────────────────┘
                                                   │
     ❷ Lấy danh sách bạn bè (cache-aside)          ▼
     ┌───────────────────────────────────────────────────────────┐
     │  friends:alice  ──HIT──▶ [u1, u2, ... u400]               │
     │        │                                                  │
     │      MISS ──▶ MySQL SELECT friend_id FROM friendship      │
     │               WHERE user_id=alice                         │
     │               ⚠ + lọc privacy exceptions (SERVER-SIDE)    │
     └───────────────────────────────────────────────────────────┘
                                                   │
     ❸ Batch lấy vị trí — MGET 1 round-trip        ▼
     ┌───────────────────────────────────────────────────────────┐
     │  MGET loc:u1 loc:u2 loc:u3 ... loc:u400                   │
     │  ┌─────────────────────────────────────────────────────┐  │
     │  │ u1 → {21.03,105.85,ts}   ✓ online                   │  │
     │  │ u2 → nil                 ✗ TTL hết → offline > 10ph │  │
     │  │ u3 → {21.05,105.80,ts}   ✓ online                   │  │
     │  │ ...                                                 │  │
     │  └─────────────────────────────────────────────────────┘  │
     │  Kết quả: ~40 người online / 400 bạn                      │
     └───────────────────────────────────────────────────────────┘
                                                   │
     ❹ Tính khoảng cách + lọc                      ▼
     ┌───────────────────────────────────────────────────────────┐
     │  for each online friend:                                  │
     │      bounding box check  (rẻ)                             │
     │      → haversine(alice, friend)  (~40 phép tính)          │
     │      → keep if d ≤ 8000m                                  │
     │  sort by distance ASC                                     │
     │                                                           │
     │  ⏱ 40 phép Haversine ≈ 2 microseconds. Không phải bottleneck.│
     └───────────────────────────────────────────────────────────┘
                                                   │
     ❺ SUBSCRIBE channel của TẤT CẢ 400 bạn        ▼
     ┌───────────────────────────────────────────────────────────┐
     │  ⚠ Subscribe CẢ những người đang ở xa!                    │
     │    Vì sao? Họ có thể đi vào bán kính bất cứ lúc nào.      │
     │    Nếu chỉ subscribe người gần → không bao giờ biết        │
     │    khi bạn ở xa tiến lại gần. (Interviewer HAY GÀI câu này)│
     └───────────────────────────────────────────────────────────┘
                                                   │
     ❻ Trả friends_snapshot                        ▼
                                              ┌────────┐
                                              │ Alice  │
                                              │  📱    │ hiển thị map
                                              └────────┘
```

### 9.1 ⭐ Insight quan trọng nhất của bài

```
   Câu hỏi: "Tìm bạn bè trong bán kính 8km" — dùng geospatial index nào?

   ┌───────────────────────────────────────────────────────────────┐
   │  Tập ứng viên chỉ có 400 người, và ta ĐÃ BIẾT họ là ai.       │
   │                                                               │
   │  MGET 400 key  (1 round-trip, ~1ms)                           │
   │  + 400 phép Haversine (~20 microseconds)                      │
   │  = xong.                                                      │
   │                                                               │
   │  Geohash/S2/Quadtree giải bài toán: "tìm trong 100 TRIỆU điểm"│
   │  Ở đây ta chỉ có 400 điểm.                                    │
   │                                                               │
   │  → Dùng geo index ở đây = dùng búa tạ đóng đinh ghim. 🔨📌     │
   └───────────────────────────────────────────────────────────────┘

   Geo index CHỈ cần khi:
     • Mở rộng sang "nearby strangers" (Tinder, Yelp)
     • User có 100K+ followers (xem mục 23)
     • Geofencing đa giác (khu vực tùy ý)
```

---

## 10. Geospatial Indexing Deep Dive

> Phần này cần khi mở rộng bài toán sang **nearby strangers** hoặc **geofencing**.
> Interviewer rất hay lái sang đây để test chiều sâu.

### 10.1 Bức tranh tổng thể

```
        BÀI TOÁN GỐC: không gian 2 chiều, index chỉ hiểu 1 chiều
        ────────────────────────────────────────────────────────
        Làm sao map (lat, lng) → một số duy nhất mà 2 điểm gần nhau
        về địa lý cũng gần nhau về giá trị số?

        → Đáp án: SPACE-FILLING CURVE

   Z-ORDER CURVE (Geohash)          HILBERT CURVE (S2)
   ┌───┬───┬───┬───┐                ┌───┬───┬───┬───┐
   │ 0─┼─1 │ 4─┼─5 │                │ 0 │ 3─┼─4 │ 5 │
   │ │ │ ↙ │ │ │ ↙ │                │ │ ↘ │ ↑ │ ↓ │ │ │
   │ 2─┼─3 │ 6─┼─7 │                │ 1─┼─2 │ 7─┼─6 │
   ├───┼───┼───┼───┤                ├───┼───┼───┼───┤
   │ 8─┼─9 │12─┼13 │                │14─┼13 │ 8─┼─9 │
   │ │ │ ↙ │ │ │ ↙ │                │ ↑ │ ↓ │ ↑ │ ↓ │
   │10─┼11 │14─┼15 │                │15 │12─┼11 │10 │
   └───┴───┴───┴───┘                └───┴───┴───┴───┘
   ⚠ Có "bước nhảy dài"             ✓ Luôn di chuyển sang ô kề
     (từ 3 → 4 nhảy xa)               → locality tốt hơn
   → 2 điểm gần nhau có thể
     có prefix rất khác nhau
```

### 10.2 Geohash

```
   CÁCH HOẠT ĐỘNG: chia đôi đệ quy, interleave bit
   ─────────────────────────────────────────────────
   lng ∈ [-180, 180]  →  bit chẵn (0,2,4,...)
   lat ∈ [-90, 90]    →  bit lẻ  (1,3,5,...)

   Hà Nội (21.0285, 105.8542):
     lng bits: 1 1 0 1 0 ...
     lat bits: 1 0 1 1 0 ...
     interleave: 11 10 01 11 00 ... → base32 → "w7er8u"

   PRECISION TABLE
   ┌────────┬──────────────────┬─────────────────────┐
   │ Length │ Cell width       │ Dùng khi            │
   ├────────┼──────────────────┼─────────────────────┤
   │   4    │ 39.1km × 19.5km  │ thành phố           │
   │   5    │ 4.9km × 4.9km    │ quận                │
   │   6    │ 1.2km × 0.6km    │ ⭐ nearby ~1km       │
   │   7    │ 153m × 153m      │ khu phố             │
   │   8    │ 38m × 19m        │ tòa nhà             │
   └────────┴──────────────────┴─────────────────────┘

   ⚠ BOUNDARY PROBLEM — lý do PHẢI query 9 ô
   ┌─────────┬─────────┬─────────┐
   │ w7er8s  │ w7er8t  │ w7er8w  │
   ├─────────┼─────────┼─────────┤        A và B cách nhau 5 mét
   │ w7er8k  │ w7er8u  │ w7er8v  │        nhưng prefix hoàn toàn khác!
   │      A ●│● B      │         │        → nếu chỉ query ô của A
   ├─────────┼─────────┼─────────┤          sẽ MISS B hoàn toàn
   │ w7er8h  │ w7er8j  │ w7er8n  │
   └─────────┴─────────┴─────────┘
     → Luôn query ô trung tâm + 8 ô lân cận
     → Trường hợp cực đoan: 2 điểm hai bên kinh tuyến gốc
       (lng = -0.001 và +0.001) có geohash khác từ KÝ TỰ ĐẦU TIÊN
```

```java
public final class GeohashUtils {

    private static final char[] BASE32 = "0123456789bcdefghjkmnpqrstuvwxyz".toCharArray();

    public static String encode(double lat, double lng, int precision) {
        double[] latRange = {-90.0, 90.0};
        double[] lngRange = {-180.0, 180.0};
        StringBuilder sb = new StringBuilder(precision);

        boolean isLng = true;   // bit chẵn thuộc về longitude
        int bit = 0, ch = 0;

        while (sb.length() < precision) {
            double[] range = isLng ? lngRange : latRange;
            double value  = isLng ? lng : lat;
            double mid    = (range[0] + range[1]) / 2;

            if (value > mid) { ch = (ch << 1) | 1; range[0] = mid; }
            else             { ch = ch << 1;       range[1] = mid; }

            isLng = !isLng;
            if (++bit == 5) {                     // đủ 5 bit → 1 ký tự base32
                sb.append(BASE32[ch]);
                bit = 0; ch = 0;
            }
        }
        return sb.toString();
    }

    /** Trả về 9 ô: ô trung tâm + 8 lân cận. BẮT BUỘC dùng khi query. */
    public static List<String> neighborsIncludingSelf(double lat, double lng, int precision) {
        double latStep = 180.0 / Math.pow(2, (precision * 5) / 2);
        double lngStep = 360.0 / Math.pow(2, (precision * 5 + 1) / 2);

        List<String> cells = new ArrayList<>(9);
        for (int dLat = -1; dLat <= 1; dLat++) {
            for (int dLng = -1; dLng <= 1; dLng++) {
                double nLat = clampLat(lat + dLat * latStep);
                double nLng = wrapLng(lng + dLng * lngStep);
                cells.add(encode(nLat, nLng, precision));
            }
        }
        return cells.stream().distinct().toList();
    }

    private static double clampLat(double lat) { return Math.max(-90, Math.min(90, lat)); }
    private static double wrapLng(double lng)  { return ((lng + 540) % 360) - 180; }
}
```

### 10.3 Google S2

```
   BƯỚC 1: Chiếu mặt cầu lên 6 mặt của lập phương ngoại tiếp
   ┌──────────────────────────────────────────────────────┐
   │              ╱────────╲                              │
   │            ╱   🌍 Earth ╲        ┌───┐               │
   │           │              │  ───▶ │ 6 │ faces         │
   │            ╲            ╱        │mặt│ (0..5)        │
   │              ╲────────╱          └───┘               │
   │  (tránh méo cực đoan ở hai cực như Mercator/geohash) │
   └──────────────────────────────────────────────────────┘

   BƯỚC 2: Chia đệ quy mỗi mặt thành 4 (quadtree), tới 31 level
   BƯỚC 3: Đánh số theo HILBERT CURVE → cell id 64-bit

   CELL ID LAYOUT (64 bit)
   ┌───┬──────────────────────────────────────────┬───┐
   │face│         position on Hilbert curve       │ 1 │ ← sentinel bit
   │3bit│              (60 bit)                   │bit│    đánh dấu level
   └───┴──────────────────────────────────────────┴───┘

   ⭐ SIÊU NĂNG LỰC: REGION COVER
   Biểu diễn một hình tròn/đa giác BẤT KỲ bằng tập cell ở nhiều level

              ┌──┬──┬──┬──┐
              │  │▓▓│▓▓│  │      ▓ = cell nhỏ (level cao) ở viền
              ├──┼──┼──┼──┤      █ = cell lớn (level thấp) ở giữa
              │▓▓│██████│▓▓│
              ├──┤██████├──┤      → Query 1 vùng tròn trở thành
              │▓▓│██████│▓▓│        vài chục RANGE QUERY trên
              ├──┼──┼──┼──┤        cell id → dùng được B-tree/LSM
              │  │▓▓│▓▓│  │        của BẤT KỲ database nào!
              └──┴──┴──┴──┘

   Ai dùng: Google Maps, Tinder, Foursquare, MongoDB (geo index nội bộ)
```

```java
// Dùng thư viện io.sgr:s2-geometry-library-java
public class S2Service {

    private static final int LEVEL = 13;   // ~1.2 km cell

    public long cellIdOf(double lat, double lng) {
        S2LatLng ll = S2LatLng.fromDegrees(lat, lng);
        return S2CellId.fromLatLng(ll).parent(LEVEL).id();
    }

    /**
     * Sinh danh sách RANGE để query database.
     * Đây là điểm mạnh nhất của S2: mọi vùng → tập [min, max] trên cell id.
     */
    public List<long[]> coveringRangesForCircle(double lat, double lng, double radiusMeters) {
        S2LatLng center = S2LatLng.fromDegrees(lat, lng);
        double radiusRadians = radiusMeters / 6_371_000.0;
        S2Cap cap = S2Cap.fromAxisAngle(center.toPoint(), S1Angle.radians(radiusRadians));

        S2RegionCoverer coverer = new S2RegionCoverer();
        coverer.setMinLevel(10);
        coverer.setMaxLevel(15);
        coverer.setMaxCells(20);          // trade-off: nhiều cell = chính xác hơn nhưng query nhiều hơn

        S2CellUnion union = coverer.getCovering(cap);

        return union.cellIds().stream()
                .map(id -> new long[]{ id.rangeMin().id(), id.rangeMax().id() })
                .toList();
        // → SELECT * FROM places WHERE s2_cell BETWEEN ? AND ?  (lặp cho từng range)
    }
}
```

### 10.4 Uber H3 (lục giác)

```
   VÌ SAO LỤC GIÁC?
   ────────────────────────────────────────────────────────────
   HÌNH VUÔNG                        LỤC GIÁC
   ┌───┬───┬───┐                        ⬡   ⬡
   │ d │ d │ d │   d = 1               ⬡  ⬢  ⬡     tất cả 6 neighbor
   ├───┼───┼───┤   d'= √2 ≈ 1.41        ⬡   ⬡      cách tâm ĐỀU NHAU
   │ d │ ▓ │ d │                                    (khoảng cách = 1)
   ├───┼───┼───┤   ⚠ neighbor chéo
   │ d'│ d │ d'│     XA HƠN 41%!        ✓ Không có "neighbor chéo"
   └───┴───┴───┘                        ✓ Lý tưởng cho: surge pricing,
   → tính "vùng lân cận" bị lệch          smoothing, flow analysis

   ⚠ NHƯỢC ĐIỂM
   • Lục giác KHÔNG chia hết thành lục giác con → subdivision xấp xỉ (~7 con)
     → parent/child không lồng nhau hoàn hảo như quadtree
   • Có đúng 12 PENTAGON trên toàn cầu (hệ quả topo của icosahedron)
     → phải xử lý edge case (Uber đặt chúng ở giữa đại dương)

   RESOLUTION: 0 (~1100km) → 15 (~0.5m).  Res 9 ≈ 174m cạnh — hay dùng nhất.
```

```java
public class H3Service {
    private final H3Core h3 = H3Core.newInstance();
    private static final int RES = 9;   // ~174m edge

    public String cellOf(double lat, double lng) {
        return h3.latLngToCellAddress(lat, lng, RES);
    }

    /** k-ring: tất cả cell trong bán kính k bước — dùng thay "9 ô" của geohash. */
    public List<String> cellsWithinRadius(double lat, double lng, double radiusMeters) {
        double edgeLength = h3.getHexagonEdgeLengthAvg(RES, LengthUnit.m);
        int k = (int) Math.ceil(radiusMeters / (edgeLength * 1.5));
        return h3.gridDiskUnsafe(cellOf(lat, lng), k).stream().flatMap(List::stream).toList();
    }
}
```

### 10.5 Redis GEO

```
   BÊN TRONG LÀ GÌ?  → Sorted Set với score = geohash 52-bit
   ┌──────────────────────────────────────────────────────────┐
   │  GEOADD drivers 105.8542 21.0285 "driver:1"              │
   │        ↓ tương đương                                     │
   │  ZADD drivers <geohash52bit> "driver:1"                  │
   │                                                          │
   │  GEOSEARCH drivers FROMLONLAT 105.85 21.02               │
   │            BYRADIUS 5 km ASC                             │
   │        ↓ bên trong                                       │
   │  ZRANGEBYSCORE cho 9 ô geohash + lọc Haversine chính xác │
   └──────────────────────────────────────────────────────────┘

   ✓ Sub-millisecond, in-memory, hoàn hảo cho DỮ LIỆU ĐỘNG
   ✗ Không filter thuộc tính ("quán mở cửa, rating>4")
   ✗ 1 key = 1 sorted set → khó shard; phải tự chia theo region/city
```

```java
@Service
@RequiredArgsConstructor
public class RedisGeoService {
    private final StringRedisTemplate redis;

    /** Shard thủ công theo thành phố để 1 key không phình quá lớn. */
    private String key(String cityCode) { return "geo:drivers:" + cityCode; }

    public void updatePosition(String cityCode, long userId, double lat, double lng) {
        redis.opsForGeo().add(key(cityCode),
                new Point(lng, lat),            // ⚠ Redis nhận (lng, lat) — dễ nhầm!
                String.valueOf(userId));
    }

    public List<Long> nearby(String cityCode, double lat, double lng, double radiusM, int limit) {
        var args = RedisGeoCommands.GeoRadiusCommandArgs.newGeoRadiusArgs()
                .includeDistance().sortAscending().limit(limit);

        var results = redis.opsForGeo().radius(
                key(cityCode),
                new Circle(new Point(lng, lat), new Distance(radiusM, Metrics.METERS)),
                args);

        return results.getContent().stream()
                .map(r -> Long.parseLong(r.getContent().getName()))
                .toList();
    }
}
```

### 10.6 Elasticsearch & PostGIS

```
   ELASTICSEARCH (geo_point → BKD tree)
   ┌────────────────────────────────────────────────────────────┐
   │ ⭐ MẠNH KHI: geo + full-text + filter thuộc tính KẾT HỢP    │
   │   "quán cà phê" AND rating>4 AND open_now AND within 2km    │
   │                                                            │
   │ ✗ Near-real-time (refresh interval ~1s)                     │
   │ ✗ Ghi 334K/s liên tục = SAI CÔNG CỤ (segment merge địa ngục)│
   └────────────────────────────────────────────────────────────┘

   POSTGIS (GiST / R-tree trên geometry)
   ┌────────────────────────────────────────────────────────────┐
   │ ⭐ MẠNH KHI: đúng đắn toán học nhất (geodesic trên ellipsoid)│
   │   ST_DWithin, ST_Distance, polygon intersection, routing    │
   │   → dữ liệu TĨNH: nhà hàng, trạm xe, ranh giới hành chính   │
   │                                                            │
   │ ✗ Mỗi UPDATE phải rebalance R-tree → 334K/s là bất khả thi │
   └────────────────────────────────────────────────────────────┘
```

```sql
-- PostGIS: dữ liệu tĩnh
CREATE INDEX idx_places_geog ON places USING GIST (geog);

SELECT id, name, ST_Distance(geog, ST_MakePoint(105.8542, 21.0285)::geography) AS dist_m
FROM places
WHERE ST_DWithin(geog, ST_MakePoint(105.8542, 21.0285)::geography, 8000)
ORDER BY dist_m LIMIT 50;
```

### 10.7 Bảng so sánh cuối (học thuộc bảng này)

| | Cấu trúc | Write throughput | Query phong phú | Shard dễ? | Dùng khi |
|---|---|---|---|---|---|
| **Geohash** | Z-order + string prefix | Cao (chỉ là string) | Thấp | ✓ Rất dễ | Tự build, cần đơn giản |
| **S2** | Hilbert + cube proj | Cao | Trung bình | ✓ Range-based | Geofencing đa giác, cell đều |
| **H3** | Hexagon hierarchy | Cao | Trung bình | ✓ | Phân tích lưới, surge pricing |
| **Redis GEO** | Sorted set (geohash 52b) | ⭐ Rất cao | Thấp | ⚠ Thủ công | Dữ liệu động, hot, in-memory |
| **Elasticsearch** | BKD tree | Trung bình | ⭐ Rất cao | ✓ | Geo + text + filter |
| **PostGIS** | GiST / R-tree | Thấp | ⭐ Rất cao | ⚠ Khó | Dữ liệu tĩnh, chính xác cao |

**Quyết định cho bài này:**
- Core flow (bạn bè): **không dùng geo index nào cả** — MGET + Haversine.
- Nếu mở rộng nearby strangers: **Redis GEO** (hot, ephemeral) hoặc tự build **S2 cell + Redis Set**.
- Geofencing đa giác: **S2 region cover**.

---

## 11. Tính khoảng cách bằng Haversine

### 11.1 Trực giác hình học

```
                        ● B (lat2, lng2)
                     ╱  ┊
                  ╱     ┊  ⌒ GREAT-CIRCLE distance (Haversine)
               ╱        ┊     = cung tròn trên bề mặt cầu
            ╱           ┊
       A ●─────────────┄┘
      (lat1,lng1)
             ╲         ╱
               ╲     ╱      ← Euclidean (đường thẳng xuyên lòng đất)
                 ╲ ╱          ❌ SAI cho tọa độ địa lý
                  ●
              tâm Trái Đất

   Công thức:
     Δφ = φ₂ - φ₁        (hiệu vĩ độ, radian)
     Δλ = λ₂ - λ₁        (hiệu kinh độ, radian)
     a  = sin²(Δφ/2) + cos φ₁ · cos φ₂ · sin²(Δλ/2)
     c  = 2 · atan2(√a, √(1−a))
     d  = R · c          (R = 6,371,000 m)
```

### 11.2 Java implementation (production)

```java
public final class GeoUtils {

    private static final double EARTH_RADIUS_M = 6_371_000.0;
    private static final double DEG_TO_RAD     = Math.PI / 180.0;
    private static final double METERS_PER_DEG_LAT = 111_320.0;

    private GeoUtils() {}

    /** Haversine — great-circle distance, sai số ~0.5% (Trái Đất là ellipsoid). */
    public static double haversineMeters(double lat1, double lng1,
                                         double lat2, double lng2) {
        double phi1 = lat1 * DEG_TO_RAD;
        double phi2 = lat2 * DEG_TO_RAD;
        double dPhi = (lat2 - lat1) * DEG_TO_RAD;
        double dLambda = (lng2 - lng1) * DEG_TO_RAD;

        double sinDPhi = Math.sin(dPhi / 2);
        double sinDLambda = Math.sin(dLambda / 2);

        double a = sinDPhi * sinDPhi
                 + Math.cos(phi1) * Math.cos(phi2) * sinDLambda * sinDLambda;

        return 2 * EARTH_RADIUS_M * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    }

    /**
     * ⭐ BOUNDING BOX PRE-FILTER — tối ưu quan trọng nhất ở scale 13.4M msg/s.
     * Chỉ dùng phép trừ + so sánh, KHÔNG có lượng giác.
     * Loại được >90% cặp trước khi chạm tới Haversine.
     */
    public static boolean withinBoundingBox(Location a, Location b, double radiusM) {
        double dLatM = Math.abs(a.lat() - b.lat()) * METERS_PER_DEG_LAT;
        if (dLatM > radiusM) return false;

        // 1 độ kinh tuyến co lại theo cos(lat) — ở xích đạo 111km, ở cực = 0
        double metersPerDegLng = METERS_PER_DEG_LAT * Math.cos(a.lat() * DEG_TO_RAD);
        double dLngM = Math.abs(a.lng() - b.lng()) * metersPerDegLng;

        return dLngM <= radiusM;
    }

    /**
     * Equirectangular approximation — nhanh hơn ~3x, sai số <0.1% khi d < 50km.
     * Dùng khi cần sort hàng nghìn điểm theo khoảng cách.
     */
    public static double approxMeters(double lat1, double lng1, double lat2, double lng2) {
        double x = (lng2 - lng1) * DEG_TO_RAD * Math.cos((lat1 + lat2) * 0.5 * DEG_TO_RAD);
        double y = (lat2 - lat1) * DEG_TO_RAD;
        return EARTH_RADIUS_M * Math.sqrt(x * x + y * y);
    }

    /** Khi chỉ cần SO SÁNH/SORT, không cần giá trị thật → bỏ luôn sqrt. */
    public static double squaredApprox(double lat1, double lng1, double lat2, double lng2) {
        double x = (lng2 - lng1) * Math.cos((lat1 + lat2) * 0.5 * DEG_TO_RAD);
        double y = (lat2 - lat1);
        return x * x + y * y;
    }
}
```

### 11.3 Trade-off các công thức

```
┌──────────────────┬──────────┬───────────────┬──────────────────────────┐
│ Công thức        │ Sai số   │ Chi phí CPU   │ Dùng khi                 │
├──────────────────┼──────────┼───────────────┼──────────────────────────┤
│ Euclidean thô    │ ❌ Rất lớn│ 1x            │ ❌ Không bao giờ (lat/lng)│
│ Equirectangular  │ <0.1%    │ ~2x           │ d < 50km, cần sort nhanh │
│ Haversine        │ ~0.5%    │ ~5x           │ ⭐ Mặc định — đủ tốt      │
│ Vincenty         │ ~0.0001% │ ~50x (lặp)    │ Trắc địa, hàng hải        │
│ Karney/GeoLib    │ ~1e-9    │ ~60x          │ Khoa học                 │
└──────────────────┴──────────┴───────────────┴──────────────────────────┘

Với bán kính 8km: Haversine sai ~40m. Chấp nhận được hoàn toàn —
GPS của điện thoại còn sai 5-30m.

⚡ CHIẾN LƯỢC 2 TẦNG (dùng trong onMessage của Pub/Sub):
   ┌─────────────────────┐   loại >90%   ┌────────────────────┐
   │ Bounding box check  │ ────────────▶ │ Haversine chính xác │
   │ (chỉ +,-,so sánh)   │               │ (có sin/cos/atan2) │
   └─────────────────────┘               └────────────────────┘
   → giảm ~85% CPU cho tầng fanout
```

---

## 12. Cache Strategy

```
┌───────────────────────────────────────────────────────────────────────┐
│  CACHE 1 — LOCATION CACHE                                             │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ Pattern : WRITE-THROUGH (mọi update ghi thẳng Redis)            │  │
│  │ Key     : loc:{user_id}          TTL: 600s                      │  │
│  │ Shard   : consistent hash theo user_id, ~10-20 shard            │  │
│  │ Eviction: KHÔNG cần LRU — TTL tự lo                             │  │
│  │                                                                 │  │
│  │ ⭐ TTL = LOGIC NGHIỆP VỤ, không chỉ là dọn rác:                  │  │
│  │    key hết hạn ⟺ user offline > 10 phút ⟺ biến mất khỏi map    │  │
│  │    → không cần cron job, không cần tombstone, không cần flag    │  │
│  └─────────────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────────────┤
│  CACHE 2 — FRIENDS CACHE                                              │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ Pattern : CACHE-ASIDE (miss → MySQL → fill)                     │  │
│  │ Key     : friends:{user_id}   TYPE: SET    TTL: 6h              │  │
│  │ Invalidate: event-driven khi kết bạn/hủy bạn/đổi privacy        │  │
│  │             (publish lên Kafka topic friendship-changes)        │  │
│  │ Lý do TTL dài: friendship thay đổi rất hiếm                     │  │
│  └─────────────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────────────┤
│  CACHE 3 — IN-PROCESS LOCATION (⭐ quan trọng nhất về performance)     │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ Caffeine map trong WS server: userId → vị trí cuối cùng         │  │
│  │ Vì sao: onMessage chạy 13.4M lần/s. Nếu mỗi lần gọi Redis       │  │
│  │         để lấy vị trí subscriber → 13.4M GET/s → SẬP.           │  │
│  │ Vì sao AN TOÀN: subscriber đang connect chính server này,       │  │
│  │         nên server LUÔN có vị trí mới nhất của họ (họ vừa gửi). │  │
│  └─────────────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────────────┤
│  ❌ KHÔNG CACHE: kết quả "nearby list"                                │
│     Thay đổi mỗi 30s → tính lại (2 microseconds) rẻ hơn invalidate.   │
└───────────────────────────────────────────────────────────────────────┘
```

```java
@Component
public class InProcessLocationCache {

    // Chỉ giữ vị trí của user ĐANG connect vào server này (~100K entry)
    private final Cache<Long, Location> cache = Caffeine.newBuilder()
            .maximumSize(150_000)
            .expireAfterWrite(Duration.ofMinutes(10))
            .recordStats()                       // export ra Prometheus
            .build();

    public void put(long userId, Location loc) { cache.put(userId, loc); }

    public @Nullable Location get(long userId) { return cache.getIfPresent(userId); }
}
```

---

## 13. Database & Storage Choices

```
              QUYẾT ĐỊNH LƯU TRỮ THEO ĐẶC TÍNH DỮ LIỆU
   ┌──────────────────────────────────────────────────────────────┐
   │                    Dữ liệu này...                            │
   └───────────────────────────┬──────────────────────────────────┘
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
   Ephemeral, đọc/ghi   Append-only, khối    Có quan hệ, cần
   cực nhanh, mất       lượng khổng lồ,      transaction, đọc
   được?                không cần join?      nhiều ghi ít?
          │                    │                    │
          ▼                    ▼                    ▼
   ┌────────────┐        ┌──────────┐        ┌──────────────┐
   │   REDIS    │        │CASSANDRA │        │ MySQL sharded│
   │ location   │        │ history  │        │ friendship   │
   │ friends    │        │ 220TB/yr │        │ settings     │
   │ pub/sub    │        │          │        │              │
   └────────────┘        └──────────┘        └──────────────┘
```

| Dữ liệu | Lựa chọn | Lý do kỹ thuật | Phương án loại |
|---|---|---|---|
| Vị trí hiện tại | **Redis** | In-memory 334K QPS; TTL native làm offline-detection; mất data tự hồi 30s | PostgreSQL: WAL + index rebalance chết ở 334K UPDATE/s |
| Message routing | **Redis Pub/Sub** | Channel rỗng ~free (100M channel OK); fanout in-memory; at-most-once đủ | Kafka: 100M topic bất khả thi; RabbitMQ: routing table quá nặng |
| Buffer/pipeline | **Kafka** | Absorb spike; replay; nhiều consumer độc lập (history/geofence/ML) | Ghi thẳng DB: hot path coupling với DB latency |
| Lịch sử vị trí | **Cassandra** | LSM-tree tối ưu write; linear scale; TTL per-row cho retention; partition by user → GDPR delete dễ | HBase (vận hành nặng hơn); S3 (không query theo user+time) |
| Friendship/settings | **MySQL sharded** | Cần transaction khi kết bạn; read-heavy có cache che | Graph DB nếu cần traversal nhiều hop |
| Analytics dài hạn | **S3 + Parquet** (từ Kafka) | Rẻ, batch query bằng Spark/Athena | — |

---

## 14. Privacy & Security

```
        🔒 LOCATION = LOẠI DỮ LIỆU NHẠY CẢM NHẤT
        Rò rỉ location → stalking → nguy hiểm tính mạng thật.
        Đây KHÔNG phải afterthought. Nói ra sớm = điểm cộng lớn.

┌─────────────────────────────────────────────────────────────────────┐
│  TẦNG 1 — CONSENT                                                   │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ • Opt-in, mặc định TẮT (globally_enabled = FALSE)             │  │
│  │ • Per-friend visibility (exceptions table)                    │  │
│  │ • Ghost mode có hẹn giờ (ghost_mode_until)                    │  │
│  │ • "Chỉ chia sẻ khi app đang mở" (foreground-only)             │  │
│  │ • Nhắc lại định kỳ: "Bạn đang chia sẻ vị trí với 12 người"    │  │
│  └───────────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────┤
│  TẦNG 2 — ENFORCEMENT (⚠ PHẢI Ở SERVER)                             │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │        ❌ SAI                        ✅ ĐÚNG                   │  │
│  │  Server gửi hết → client lọc   Server quyết định gửi hay không│  │
│  │  (client bị mod = lộ hết)      (client mod cũng vô hại)       │  │
│  │                                                               │  │
│  │  Enforce tại 2 điểm:                                          │  │
│  │   1. Khi subscribe: không cho subscribe channel nếu bị chặn   │  │
│  │   2. Khi push: kiểm tra lại (defense in depth)                │  │
│  └───────────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────┤
│  TẦNG 3 — DATA MINIMIZATION                                         │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ • Location fuzzing cho vòng bạn xa: "~2 km" thay vì tọa độ    │  │
│  │ • Snap về grid 500m thay vì điểm chính xác                    │  │
│  │ • Retention 90 ngày (Cassandra TTL), sau đó chỉ giữ aggregate │  │
│  └───────────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────┤
│  TẦNG 4 — ANTI-ABUSE                                                │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ ⚠ TRILATERATION ATTACK (bài học có thật từ Tinder 2014)       │  │
│  │                                                               │  │
│  │      P1 ●─────d1────╮                                         │  │
│  │                     ╰──▶ ✖ vị trí NẠN NHÂN                    │  │
│  │      P2 ●─────d2────╯       (giải hệ 3 phương trình đường tròn)│  │
│  │      P3 ●─────d3────╯                                         │  │
│  │                                                               │  │
│  │  Kẻ xấu di chuyển tới 3 điểm, đọc "khoảng cách chính xác"     │  │
│  │  → tính ra tọa độ nạn nhân với sai số vài mét.                │  │
│  │                                                               │  │
│  │  🛡 Phòng chống:                                              │  │
│  │   • Quantize khoảng cách theo bucket ("< 1km", "1-5km")       │  │
│  │   • Thêm nhiễu ngẫu nhiên CỐ ĐỊNH theo cặp (A,B) — nếu random │  │
│  │     mỗi lần, kẻ xấu lấy trung bình nhiều lần là khử được nhiễu │  │
│  │   • Rate-limit số lần query vị trí 1 người                    │  │
│  └───────────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────┤
│  TẦNG 5 — INFRASTRUCTURE                                            │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ • TLS 1.3 in transit; encryption at rest (Cassandra + Redis)  │  │
│  │ • AUDIT LOG mọi truy cập NỘI BỘ vào location data             │  │
│  │   (nhân viên xem lén là scandal có thật của Uber "God View")  │  │
│  │ • GDPR: right-to-be-forgotten → DELETE theo partition user_id  │  │
│  │ • GPS spoofing detection: vận tốc suy ra > 1000 km/h → flag   │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

```java
@Service
@RequiredArgsConstructor
public class PrivacyEnforcer {

    private final SettingsRepository settings;
    private final Cache<Long, SharingSettings> settingsCache;

    /** Gọi tại CẢ HAI điểm: khi subscribe và khi push (defense in depth). */
    public boolean canSee(long viewerId, long targetId) {
        SharingSettings s = settingsCache.get(targetId, settings::load);

        if (!s.globallyEnabled())                       return false;
        if (s.ghostModeUntil() != null
                && s.ghostModeUntil().isAfter(Instant.now()))  return false;
        if (s.blockedViewers().contains(viewerId))      return false;
        if (!s.friendIds().contains(viewerId))          return false;   // phải là bạn

        return true;
    }

    /** Làm mờ vị trí theo mức riêng tư của target. */
    public Location applyPrecision(Location loc, SharingSettings s) {
        return switch (s.precisionLevel()) {
            case EXACT -> loc;
            case FUZZY_500M -> snapToGrid(loc, 500);
            case FUZZY_1KM  -> snapToGrid(loc, 1000);
            case CITY_ONLY  -> cityCentroidOf(loc);
        };
    }

    private Location snapToGrid(Location l, double gridMeters) {
        double latStep = gridMeters / 111_320.0;
        double lngStep = gridMeters / (111_320.0 * Math.cos(Math.toRadians(l.lat())));
        return new Location(
                Math.round(l.lat() / latStep) * latStep,
                Math.round(l.lng() / lngStep) * lngStep,
                l.ts());
    }
}

@Component
public class LocationValidator {
    private static final double MAX_SPEED_MPS = 300;   // ~1080 km/h (máy bay)

    /** Chống GPS spoofing: kiểm tra vận tốc suy ra từ 2 điểm liên tiếp. */
    public boolean isPlausible(Location prev, Location curr) {
        if (prev == null) return true;
        long dtSec = (curr.ts() - prev.ts()) / 1000;
        if (dtSec <= 0) return false;                  // timestamp lùi → nghi ngờ

        double dist = GeoUtils.haversineMeters(
                prev.lat(), prev.lng(), curr.lat(), curr.lng());
        return (dist / dtSec) <= MAX_SPEED_MPS;
    }
}
```

---

## 15. Mobile Client Considerations

```
   🔋 BATTERY BUDGET — ràng buộc THẬT, không phải lý thuyết
   ┌─────────────────────────────────────────────────────────────┐
   │ GPS liên tục         : ~30-50% pin/giờ  ❌                   │
   │ Network location     : ~5%  pin/giờ     ✓                   │
   │ WebSocket idle       : ~1-2% pin/giờ    ✓                   │
   │ Mục tiêu tổng        : < 5% pin/giờ khi app active           │
   └─────────────────────────────────────────────────────────────┘

   ⚙ ADAPTIVE UPDATE INTERVAL (dùng accelerometer)
   ┌──────────────┬──────────────┬──────────────┬──────────────┐
   │ Trạng thái   │ Phát hiện    │ Interval     │ Nguồn vị trí │
   ├──────────────┼──────────────┼──────────────┼──────────────┤
   │ Đứng yên     │ accel ~0     │ 5 phút       │ Network/WiFi │
   │ Đi bộ        │ 1-2 m/s      │ 30s          │ Network      │
   │ Xe/xe máy    │ > 5 m/s      │ 15s          │ GPS          │
   │ Background   │ OS state     │ significant  │ OS callback  │
   │              │              │ change only  │              │
   └──────────────┴──────────────┴──────────────┴──────────────┘
```

### 15.1 WebSocket lifecycle trên mobile

```
   ┌──────────────────────────────────────────────────────────────┐
   │  App FOREGROUND     → WebSocket mở, update 30s                │
   │         │                                                     │
   │         ▼ user chuyển app khác                                │
   │  App BACKGROUND     → iOS: OS đóng socket sau ~30s ⚠          │
   │         │              Android: Doze mode giới hạn network    │
   │         ▼                                                     │
   │  ┌────────────────────────────────────────────────────────┐   │
   │  │ FALLBACK:                                              │   │
   │  │ • iOS: significant-location-change wakeup → HTTP POST  │   │
   │  │ • Android: WorkManager / Foreground Service + notif    │   │
   │  │ • Silent push để server "đánh thức" client khi cần     │   │
   │  └────────────────────────────────────────────────────────┘   │
   │         │ user quay lại app                                   │
   │         ▼                                                     │
   │  RECONNECT → gửi snapshot request → nhận full state          │
   └──────────────────────────────────────────────────────────────┘
```

### 15.2 ⚠ Thundering herd và JITTER

```
   KHÔNG CÓ JITTER — thảm hoạ                CÓ JITTER — an toàn
   ┌────────────────────────────┐    ┌────────────────────────────┐
   │ Sự cố mạng, 10M client mất │    │ Mỗi client random 0-30s    │
   │ kết nối cùng lúc           │    │                            │
   │                            │    │  conn/s                    │
   │  conn/s                    │    │   │  ▁▂▃▄▄▄▄▃▂▁            │
   │   │      █                 │    │   │▁▂▃████████▃▂▁          │
   │   │      █  ← 10M cùng lúc │    │   │███████████████         │
   │   │      █    → SẬP LB     │    │   └──────────────▶ t       │
   │   └──────┴───────▶ t       │    │   Trải đều → chịu được     │
   └────────────────────────────┘    └────────────────────────────┘
```

```java
// Android/Java client
public class ReconnectPolicy {

    private static final long BASE_DELAY_MS = 1_000;
    private static final long MAX_DELAY_MS  = 60_000;
    private final Random random = new Random();
    private int attempt = 0;

    /** Exponential backoff + FULL JITTER (thuật toán AWS khuyến nghị). */
    public long nextDelayMs() {
        long exp = Math.min(MAX_DELAY_MS, BASE_DELAY_MS * (1L << Math.min(attempt, 6)));
        attempt++;
        return random.nextLong(exp + 1);   // full jitter: random trong [0, exp]
    }

    public void onConnected() { attempt = 0; }
}

public class LocationUploader {

    private final Deque<Location> pending = new ArrayDeque<>();

    /**
     * Khi mất mạng rồi có lại: CHỈ gửi điểm mới nhất.
     * ❌ Đừng replay cả queue — server chỉ quan tâm vị trí HIỆN TẠI.
     * (History có thể gửi riêng bằng batch HTTP, priority thấp.)
     */
    public void onNetworkAvailable(WebSocketClient ws) {
        Location latest = pending.peekLast();
        if (latest != null) {
            ws.send(LocationUpdate.of(latest));
        }
        List<Location> forHistory = new ArrayList<>(pending);
        pending.clear();
        if (forHistory.size() > 1) {
            historyBatchApi.uploadAsync(forHistory);   // low priority, retry-able
        }
    }
}
```

### 15.3 UX/rendering
- **Interpolation**: marker di chuyển mượt giữa 2 điểm cách nhau 30s thay vì "nhảy cóc".
- **Dedupe**: bỏ qua update nếu di chuyển < 20m (nhiễu GPS) — giảm cả traffic lẫn giật hình.
- **Staleness indicator**: hiển thị "cập nhật 4 phút trước" để user không hiểu nhầm là real-time tuyệt đối.

---

## 16. Scaling Strategy

### 16.1 Scale từng tầng

```
┌─────────────────────────────────────────────────────────────────────┐
│  TẦNG 1 — WEBSOCKET (stateful về connection)                        │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ Scale ngang: thêm instance, LB consistent-hash theo user_id   │  │
│  │                                                               │  │
│  │ ⚠ VẤN ĐỀ KHÓ NHẤT: DRAINING khi deploy                        │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │ Tắt server = 100K client reconnect đồng loạt            │  │  │
│  │  │                                                         │  │  │
│  │  │ ✅ Giải pháp: GRACEFUL DRAIN                             │  │  │
│  │  │  1. LB ngừng route conn mới tới server này              │  │  │
│  │  │  2. Server gửi {"type":"reconnect_hint",                │  │  │
│  │  │       "delay_ms": <random 0..300000>} cho từng client   │  │  │
│  │  │  3. Client tự reconnect rải rác trong 5 phút            │  │  │
│  │  │  4. Sau 5 phút, đóng nốt phần còn lại                   │  │  │
│  │  │  → Rolling deploy 200 server mất ~2h nhưng KHÔNG spike  │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────┤
│  TẦNG 2 — PUB/SUB CLUSTER (bottleneck chính)                        │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  channel:{userId} ──hash──▶ shard                             │  │
│  │                                                               │  │
│  │   ┌────────┐ ┌────────┐ ┌────────┐        ┌────────┐          │  │
│  │   │Shard 0 │ │Shard 1 │ │Shard 2 │  ...   │Shard N │          │  │
│  │   │ ch:1   │ │ ch:2   │ │ ch:3   │        │        │          │  │
│  │   │ ch:11  │ │ ch:12  │ │ ch:13  │        │        │          │  │
│  │   └────────┘ └────────┘ └────────┘        └────────┘          │  │
│  │        ▲          ▲          ▲                                │  │
│  │        └──────────┴──────────┴─── etcd/ZooKeeper              │  │
│  │              service discovery: channel → shard               │  │
│  │                                                               │  │
│  │ ⚠ RESIZE CLUSTER = channel phải MIGRATE = subscriber phải     │  │
│  │   re-subscribe. Dùng CONSISTENT HASHING để chỉ 1/N channel    │  │
│  │   bị ảnh hưởng. Làm ngoài giờ cao điểm, có runbook.           │  │
│  └───────────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────┤
│  TẦNG 3 — REDIS LOCATION / CASSANDRA / KAFKA                        │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ Redis   : thêm shard, consistent hash theo user_id            │  │
│  │ Cassandra: thêm node → token ring tự rebalance (linear scale) │  │
│  │ Kafka   : tăng partition theo user_id (giữ ordering per-user) │  │
│  │ → Đây là phần DỄ NHẤT. Đừng dành nhiều thời gian nói về nó.  │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### 16.2 Multi-region

```
        ┌───────────── GeoDNS / Anycast ─────────────┐
        │                                             │
   ┌────▼────────────┐                    ┌───────────▼─────┐
   │  REGION: APAC   │                    │  REGION: US     │
   │  ┌───────────┐  │                    │  ┌───────────┐  │
   │  │ WS tier   │  │                    │  │ WS tier   │  │
   │  ├───────────┤  │                    │  ├───────────┤  │
   │  │ Redis     │  │                    │  │ Redis     │  │
   │  │ Pub/Sub   │  │                    │  │ Pub/Sub   │  │
   │  └─────┬─────┘  │                    │  └─────┬─────┘  │
   │        │        │                    │        │        │
   │  ┌─────▼─────┐  │  Kafka MirrorMaker │  ┌─────▼─────┐  │
   │  │  Kafka    │◀─┼════════════════════┼─▶│  Kafka    │  │
   │  └───────────┘  │  (chỉ replicate    │  └───────────┘  │
   │                 │   cặp bạn CROSS-   │                 │
   │  Cassandra ◀────┼───REGION)──────────┼──▶ Cassandra    │
   │  (multi-DC repl)│                    │  (multi-DC repl)│
   └─────────────────┘                    └─────────────────┘

   💡 KEY INSIGHT: bạn bè thường CÙNG KHU VỰC ĐỊA LÝ.
      Cross-region friendship chỉ chiếm ~5-10% → traffic xuyên vùng
      là thiểu số → không cần replicate toàn bộ, chỉ replicate
      channel của user có bạn ở region khác.
```

### 16.3 Nếu phải scale thêm 10× nữa — tối ưu fanout

```
   HIỆN TẠI: subscribe TẤT CẢ 400 bạn → 13.4M msg/s
   ┌─────────────────────────────────────────────────────────┐
   │  Alice subscribe: [Bob, Carol, ..., 400 người]          │
   │  Kể cả Dave đang ở Tokyo (cách 4000km)                  │
   │  → 90% message bị DROP sau khi tính Haversine           │
   └─────────────────────────────────────────────────────────┘
                            │
                            ▼ TỐI ƯU
   GEO-SCOPED SUBSCRIPTION: chỉ subscribe bạn ở vùng gần
   ┌─────────────────────────────────────────────────────────┐
   │  Thêm channel theo vùng thô: geo:{geohash4}             │
   │                                                         │
   │  Alice ở "w7er" → subscribe:                            │
   │    • channel của bạn bè có geohash4 ∈ {w7er + 8 lân cận}│
   │    • KHÔNG subscribe Dave (geohash4 = "xn76", Tokyo)    │
   │                                                         │
   │  Khi Dave bay sang Hà Nội → geohash4 đổi → hệ thống     │
   │  phát ra "region_change" event → Alice subscribe thêm   │
   │                                                         │
   │  📉 Giảm 80-90% fanout → còn ~1.5-2.5M msg/s            │
   │  📈 Trả giá: phức tạp hơn nhiều (phải theo dõi region   │
   │     change, có race condition khi qua ranh giới)        │
   │                                                         │
   │  ⚖ CHỈ LÀM KHI CẦN. Đừng làm ngay từ v1.                │
   └─────────────────────────────────────────────────────────┘
```

---

## 17. Consistency Model

```
   ┌───────────────────────────────────────────────────────────────┐
   │  CAP: chọn AP (Availability + Partition tolerance)            │
   │                                                               │
   │        C                    Vì sao KHÔNG chọn C?              │
   │       ╱ ╲                   → Vị trí đã stale ngay khi ghi.   │
   │      ╱   ╲                    Client mất 100-500ms để gửi,    │
   │     ╱  ❌ ╲                   trong lúc đó user đã di chuyển.  │
   │    ╱_______╲                  "Strong consistency" cho dữ liệu│
   │   A         P                 vốn dĩ không chính xác = vô nghĩa│
   │   ✓         ✓                                                 │
   └───────────────────────────────────────────────────────────────┘

   MỨC ĐẢM BẢO CỦA TỪNG THÀNH PHẦN
   ┌──────────────────┬─────────────────────┬────────────────────────┐
   │ Thành phần       │ Guarantee           │ Hệ quả                 │
   ├──────────────────┼─────────────────────┼────────────────────────┤
   │ Location cache   │ LWW (last-write-win)│ Update cũ đến muộn bị  │
   │                  │ theo timestamp      │ bỏ qua                 │
   │ Pub/Sub delivery │ ⭐ AT-MOST-ONCE      │ Mất msg → update sau   │
   │                  │                     │ 30s tự sửa             │
   │ Kafka → Cassandra│ AT-LEAST-ONCE       │ History có thể trùng   │
   │                  │                     │ → dedupe theo (uid,ts) │
   │ Friendship       │ Strong (MySQL txn)  │ Kết bạn là atomic      │
   │ Snapshot khi mở  │ Stale tối đa 30s    │ Chấp nhận được         │
   └──────────────────┴─────────────────────┴────────────────────────┘
```

### 17.1 ⚠ Clock skew — chi tiết ghi điểm

```java
public class LocationMerger {

    private static final long MAX_CLOCK_SKEW_MS = 60_000;

    /**
     * KHÔNG tin timestamp của client một cách mù quáng.
     * Điện thoại có thể lệch giờ vài phút, hoặc user cố tình đổi giờ máy.
     *
     * Chiến lược:
     *  • Dùng SERVER timestamp làm nguồn thời gian chính (authoritative)
     *  • Dùng CLIENT timestamp chỉ để phát hiện out-of-order trong 1 phiên
     *  • Nếu lệch quá ngưỡng → tin server, log để điều tra
     */
    public Location merge(Location existing, Location incoming, long serverNowMs) {
        long clientTs = incoming.ts();
        long skew = Math.abs(serverNowMs - clientTs);

        long effectiveTs = (skew > MAX_CLOCK_SKEW_MS) ? serverNowMs : clientTs;
        Location normalized = new Location(incoming.lat(), incoming.lng(), effectiveTs);

        if (existing == null) return normalized;
        // LWW: chỉ ghi đè nếu MỚI HƠN
        return normalized.ts() > existing.ts() ? normalized : existing;
    }
}
```

**Câu nói ghi điểm:** *"Em cố ý chọn at-most-once cho pub/sub. Nâng lên at-least-once sẽ cần offset management cho 10M consumer và dedupe phía client — chi phí phức tạp lớn để giải một vấn đề mà domain tự chữa sau 30 giây. Đó là over-engineering."*

---

## 18. Failure Scenarios

```
┌──────────────────────────────────────────────────────────────────────────┐
│ ❶ WEBSOCKET SERVER CHẾT                                                  │
│   Blast radius: 100K users                                               │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ Client phát hiện TCP close → backoff+jitter → LB route sang       │   │
│   │ server khác → re-subscribe → nhận snapshot                        │   │
│   │ ⏱ Downtime cảm nhận: 2-10s. Tự động, không cần can thiệp.        │   │
│   │ 🛡 Bảo vệ: connection limit trên server còn lại để tránh domino   │   │
│   └──────────────────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────────────┤
│ ❷ REDIS LOCATION SHARD CHẾT                                              │
│   Blast radius: 1/N users mất vị trí trong cache                         │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ Sentinel/Cluster promote replica (~10-30s)                        │   │
│   │ Nếu MẤT DATA hoàn toàn → ⭐ TỰ HỒI TRONG 30s vì client publish lại │   │
│   │ Trong lúc đó: snapshot thiếu vài bạn → DEGRADE GRACEFULLY,        │   │
│   │ không phải lỗi. Hiển thị "đang tải..." thay vì báo lỗi.           │   │
│   └──────────────────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────────────┤
│ ❸ PUB/SUB SHARD CHẾT                                                     │
│   Blast radius: fanout của 1/N channel                                   │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ Message trong lúc down → MẤT (at-most-once, đã chấp nhận)        │   │
│   │ WS server phát hiện qua etcd → re-subscribe sang replica          │   │
│   │ ⚠ Nguy hiểm ngầm: 200 WS server cùng re-subscribe → thundering    │   │
│   │   herd lên replica → phải rate-limit re-subscribe phía WS server  │   │
│   └──────────────────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────────────┤
│ ❹ CASSANDRA CHẬM / DOWN                                                  │
│   Blast radius: chỉ history bị lag                                       │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ ⭐ HOT PATH KHÔNG ẢNH HƯỞNG — vì đã có Kafka làm buffer.          │   │
│   │ Kafka giữ message (retention 7 ngày) → consumer lag tăng →        │   │
│   │ khi Cassandra hồi, consumer catch up.                             │   │
│   │ → ĐÂY CHÍNH LÀ LÝ DO ĐẶT KAFKA VÀO GIỮA. Nói ra điều này!        │   │
│   └──────────────────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────────────┤
│ ❺ THUNDERING HERD SAU OUTAGE LỚN                                         │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ 🛡 Ba lớp phòng thủ:                                              │   │
│   │   1. Client: exponential backoff + FULL JITTER                    │   │
│   │   2. LB: rate-limit handshake/s, connection queue                 │   │
│   │   3. Server: admission control — từ chối nhẹ nhàng với            │   │
│   │      Retry-After header thay vì chết                              │   │
│   └──────────────────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────────────┤
│ ❻ NETWORK PARTITION GIỮA 2 REGION                                        │
│   ┌──────────────────────────────────────────────────────────────────┐   │
│   │ Mỗi region tiếp tục phục vụ bạn bè NỘI VÙNG bình thường          │   │
│   │ Cặp bạn cross-region → hiển thị stale + badge "cập nhật 5ph trước"│   │
│   │ → Đúng tinh thần AP: degrade, không sập.                          │   │
│   └──────────────────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────────────┤
│ ❼ HOT CHANNEL (celebrity) — xem mục 23                                   │
└──────────────────────────────────────────────────────────────────────────┘
```

```java
@Component
public class CircuitBreakerConfig {

    /**
     * Kafka producer: fire-and-forget với circuit breaker.
     * Nếu Kafka down → KHÔNG được để hot path chết theo.
     * Thà mất history còn hơn mất real-time.
     */
    @Bean
    public LocationHistorySink historySink(KafkaTemplate<String, byte[]> kafka) {
        CircuitBreaker cb = CircuitBreaker.of("kafka-history",
                CircuitBreakerConfig.custom()
                        .failureRateThreshold(50)
                        .waitDurationInOpenState(Duration.ofSeconds(30))
                        .slidingWindowSize(100)
                        .build());

        return (userId, loc) -> {
            if (cb.getState() == CircuitBreaker.State.OPEN) {
                metrics.increment("history.dropped.circuit_open");
                return;                        // DROP, không throw, không block
            }
            kafka.send("location-updates", String.valueOf(userId), encode(loc))
                 .whenComplete((r, ex) -> {
                     if (ex != null) cb.onError(0, TimeUnit.MILLISECONDS, ex);
                     else            cb.onSuccess(0, TimeUnit.MILLISECONDS);
                 });
        };
    }
}
```

---

## 19. Observability Metrics

```
┌─────────────────────────────────────────────────────────────────────────┐
│  ⭐ SLI CHÍNH: END-TO-END DELIVERY LATENCY                               │
│                                                                         │
│   Alice publish          WS server nhận         Bob's client nhận       │
│        │ t0                    │ t1                   │ t2              │
│        ├────────────────────────┼──────────────────────┤                │
│        │◀───── fanout ─────────▶│◀──── push ──────────▶│                │
│                                                                         │
│   Đo bằng cách: nhúng t0 vào payload, client báo cáo (t2-t0)            │
│   SLO: p50 < 500ms, p99 < 3s                                            │
│   🔔 Alert khi p99 > 5s trong 5 phút liên tiếp                          │
└─────────────────────────────────────────────────────────────────────────┘

  DASHBOARD LAYOUT (RED + USE method)
  ┌──────────────────────┬──────────────────────┬──────────────────────┐
  │ CONNECTION HEALTH    │ THROUGHPUT           │ RESOURCE             │
  ├──────────────────────┼──────────────────────┼──────────────────────┤
  │ • concurrent_conns   │ • location_update_qps│ • redis_mem_per_shard│
  │ • conn_churn_rate ⚠  │ • fanout_msg_per_sec │ • redis_p99_latency  │
  │   (reconnect/s tăng  │ • msg_dropped_rate   │ • ws_cpu / heap      │
  │    vọt = có sự cố)   │ • filter_hit_ratio   │ • kafka_consumer_lag │
  │ • conn_duration_p50  │   (% msg qua bbox)   │ • cassandra_write_p99│
  │ • handshake_fail_rate│ • snapshot_size_p99  │ • hot_key_detection  │
  └──────────────────────┴──────────────────────┴──────────────────────┘

  MOBILE TELEMETRY (đừng quên — interviewer thích chi tiết này)
  ┌──────────────────────────────────────────────────────────────────┐
  │ • battery_drain_per_session (theo OS version, device model)      │
  │ • location_update_success_rate                                   │
  │ • ws_reconnect_count_per_session                                 │
  │ • time_to_first_snapshot (perceived latency khi mở app)          │
  └──────────────────────────────────────────────────────────────────┘
```

```java
@Aspect
@Component
@RequiredArgsConstructor
public class LatencyInstrumentation {

    private final MeterRegistry registry;

    /** Đo latency thật sự user cảm nhận: publish → push. */
    public void recordDeliveryLatency(long publishTsMs) {
        long latencyMs = System.currentTimeMillis() - publishTsMs;
        registry.timer("nearby.delivery.latency")
                .record(latencyMs, TimeUnit.MILLISECONDS);
    }

    /** Tỷ lệ message sống sót qua bounding-box filter → đo hiệu quả tối ưu. */
    public void recordFilterOutcome(boolean passedBoundingBox, boolean inRadius) {
        registry.counter("nearby.filter",
                "bbox", String.valueOf(passedBoundingBox),
                "in_radius", String.valueOf(inRadius)).increment();
    }

    /** Phát hiện hot key: channel nào có nhiều subscriber bất thường. */
    @Scheduled(fixedRate = 60_000)
    public void detectHotChannels() {
        sessions.subscriptionCounts().entrySet().stream()
                .filter(e -> e.getValue() > 5_000)
                .forEach(e -> registry.gauge("nearby.hot_channel.subscribers",
                        Tags.of("channel", String.valueOf(e.getKey())), e.getValue()));
    }
}
```

---

## 20. Notification Extension

> *"Bạn thân của bạn vừa đến gần!"* — tính năng phase 2.

```
   ┌──────────┐  location-updates topic
   │  KAFKA   │──────────────┐
   └──────────┘              ▼
                 ┌───────────────────────────────────────────┐
                 │       GEOFENCE / PROXIMITY SERVICE        │
                 │                                           │
                 │  Với mỗi update của user X:               │
                 │   1. Lấy danh sách "close friends" của X   │
                 │      đã BẬT notification (opt-in!)         │
                 │   2. Với mỗi friend F:                    │
                 │      prevState = redis.get(pair:X:F)       │
                 │      newState  = distance ≤ threshold?     │
                 │   3. Chỉ khi OUT → IN mới bắn event ⭐      │
                 │      (EDGE-TRIGGERED, không phải level)    │
                 └────────────────┬──────────────────────────┘
                                  ▼
                        ┌───────────────────┐
                        │ NOTIFICATION SVC  │
                        │  APNs / FCM       │
                        └───────────────────┘
```

### 20.1 ⚠ Vấn đề FLAPPING và giải pháp HYSTERESIS

```
   KHÔNG CÓ HYSTERESIS — spam thảm hoạ
   ┌─────────────────────────────────────────────────────────────┐
   │  Người đứng ĐÚNG RÌA bán kính, GPS nhiễu ±20m:              │
   │                                                             │
   │   distance                                                  │
   │      │      ╱╲    ╱╲    ╱╲    ╱╲                            │
   │  5km ├─────╱──╲──╱──╲──╱──╲──╱──╲──── threshold             │
   │      │    ╱    ╲╱    ╲╱    ╲╱    ╲                          │
   │      └────┴──┴──┴──┴──┴──┴──┴──┴───▶ t                      │
   │           🔔 🔔 🔔 🔔 🔔 🔔 🔔 🔔                              │
   │           → 8 notification trong 4 phút → user xoá app      │
   └─────────────────────────────────────────────────────────────┘

   CÓ HYSTERESIS — hai ngưỡng (giống thermostat)
   ┌─────────────────────────────────────────────────────────────┐
   │   distance                                                  │
   │      │                                                      │
   │  5.5km ├──────────────────────────── EXIT threshold          │
   │      │  ░░░░░ vùng đệm (dead zone) ░░░░░                     │
   │  4.5km ├──────────────────────────── ENTER threshold         │
   │      │      ╱╲    ╱╲                                        │
   │      │─────╱──╲──╱──╲───                                    │
   │      └─────┴───────────────▶ t                              │
   │            🔔 (chỉ 1 lần)                                    │
   │                                                             │
   │   IN  khi d < 4.5km                                         │
   │   OUT khi d > 5.5km                                         │
   │   Giữa 4.5-5.5km: GIỮ NGUYÊN trạng thái cũ                  │
   │   + COOLDOWN: không gửi lại cùng cặp trong 1 giờ            │
   └─────────────────────────────────────────────────────────────┘
```

```java
@Service
@RequiredArgsConstructor
public class ProximityGeofenceService {

    private static final double ENTER_THRESHOLD_M = 4_500;
    private static final double EXIT_THRESHOLD_M  = 5_500;
    private static final Duration COOLDOWN = Duration.ofHours(1);

    private final StringRedisTemplate redis;
    private final NotificationClient notifier;
    private final CloseFriendService closeFriends;
    private final LocationCacheService locationCache;

    /** Kafka consumer: nhận mỗi location update. */
    @KafkaListener(topics = "location-updates", concurrency = "32")
    public void onLocationUpdate(LocationEvent evt) {
        long moverId = evt.userId();

        // Chỉ xét "close friends" ĐÃ OPT-IN → tập nhỏ (~10-20 người),
        // không phải toàn bộ 400 bạn. Đây là điểm giữ chi phí ở mức chấp nhận được.
        for (long watcherId : closeFriends.notificationSubscribersOf(moverId)) {

            Location watcherLoc = locationCache.get(watcherId).orElse(null);
            if (watcherLoc == null) continue;              // watcher offline

            double d = GeoUtils.haversineMeters(
                    watcherLoc.lat(), watcherLoc.lng(),
                    evt.location().lat(), evt.location().lng());

            String stateKey = "pair:" + watcherId + ":" + moverId;
            boolean wasIn = "IN".equals(redis.opsForValue().get(stateKey));

            // ⭐ HYSTERESIS: hai ngưỡng khác nhau cho vào và ra
            Boolean isIn = null;
            if (!wasIn && d < ENTER_THRESHOLD_M)      isIn = true;
            else if (wasIn && d > EXIT_THRESHOLD_M)   isIn = false;
            if (isIn == null) continue;                // trong dead zone → giữ nguyên

            redis.opsForValue().set(stateKey, isIn ? "IN" : "OUT", Duration.ofDays(1));

            // ⭐ EDGE-TRIGGERED: chỉ notify khi chuyển OUT → IN
            if (isIn && acquireCooldown(watcherId, moverId)) {
                notifier.pushAsync(watcherId, NotificationTemplate.FRIEND_NEARBY,
                        Map.of("friendId", moverId, "distanceM", Math.round(d)));
            }
        }
    }

    /** SET NX EX — cooldown atomic, tránh double-send khi consumer rebalance. */
    private boolean acquireCooldown(long watcherId, long moverId) {
        String key = "cooldown:" + watcherId + ":" + moverId;
        return Boolean.TRUE.equals(
                redis.opsForValue().setIfAbsent(key, "1", COOLDOWN));
    }
}
```

### 20.2 Chi phí & giới hạn
- **KHÔNG** track tất cả 400 bạn × 100M user = 40 tỷ cặp. Chỉ track cặp đã opt-in (~10-20/user) → ~1-2 tỷ cặp, và chỉ tồn tại khi cả hai online (TTL 1 ngày).
- Notification chỉ gửi khi watcher **không** đang mở app (nếu đang mở, họ tự thấy trên map rồi).
- Quiet hours: không gửi 22h–7h theo timezone của watcher.

---

## 21. Final Recommended Architecture

```
╔═══════════════════════════════════════════════════════════════════════════╗
║                    NEARBY FRIENDS — FINAL ARCHITECTURE                    ║
║                  100M DAU · 10M concurrent · 334K writes/s                ║
╚═══════════════════════════════════════════════════════════════════════════╝

  ┌─────────────────────────────────────────────────────────────────────┐
  │ CLIENT TIER                                                         │
  │  📱 iOS / Android / Web  ·  adaptive interval  ·  backoff+jitter     │
  │  ·  in-app interpolation  ·  foreground/background fallback          │
  └───────────────────────────────┬─────────────────────────────────────┘
                                  │ WSS (TLS 1.3) + HTTPS
  ┌───────────────────────────────▼─────────────────────────────────────┐
  │ EDGE                                                                │
  │  GeoDNS ──▶ L4 LB (consistent hash by user_id) ──▶ TLS term         │
  │  + rate limit + admission control + DDoS protection                 │
  └───────────────────────────────┬─────────────────────────────────────┘
                                  │
  ┌───────────────────────────────▼─────────────────────────────────────┐
  │ WEBSOCKET TIER  ·  200 instances × 100K conns  ·  STATEFUL          │
  │  ┌────────────────────────────────────────────────────────────────┐ │
  │  │ Trách nhiệm:                                                   │ │
  │  │  • Giữ connection + subscription registry                      │ │
  │  │  • In-process Caffeine cache (vị trí user đang connect) ⭐      │ │
  │  │  • Bounding-box pre-filter → Haversine → push/drop             │ │
  │  │  • Privacy enforcement (defense in depth)                      │ │
  │  │  • Graceful drain khi deploy (reconnect_hint + jitter)         │ │
  │  └────────────────────────────────────────────────────────────────┘ │
  └──┬─────────────────┬──────────────────┬──────────────────┬──────────┘
     │ SET/MGET        │ PUBLISH/SUB      │ produce          │ read
     ▼                 ▼                  ▼                  ▼
 ┌─────────┐   ┌────────────────┐   ┌──────────┐    ┌──────────────┐
 │ REDIS   │   │ REDIS PUB/SUB  │   │  KAFKA   │    │FRIENDS CACHE │
 │LOCATION │   │ CLUSTER        │   │          │    │  (Redis)     │
 │         │   │                │   │ location-│    │ cache-aside  │
 │loc:{uid}│   │ ch:{uid}       │   │ updates  │    │ TTL 6h       │
 │TTL 600s │   │ 13.4M msg/s ⚠  │   │ 32 part. │    │ event-inval  │
 │~1GB     │   │ 80-200GB       │   │ 334K/s   │    └──────┬───────┘
 │20 shards│   │ consistent hash│   └────┬─────┘           │ miss
 └─────────┘   │ + etcd disc.   │        │                 ▼
               └────────────────┘        │          ┌─────────────┐
                                         │          │MySQL sharded│
        ┌────────────────────────────────┼──────┐   │ friendship  │
        ▼                ▼               ▼      ▼   │ settings    │
  ┌───────────┐   ┌────────────┐  ┌──────────┐ ...  └─────────────┘
  │ CASSANDRA │   │  GEOFENCE  │  │ ML / S3  │
  │ history   │   │  SERVICE   │  │ analytics│
  │ TTL 90d   │   │ hysteresis │  │  Parquet │
  │ 220TB/yr  │   │ + cooldown │  │          │
  └───────────┘   └─────┬──────┘  └──────────┘
                        ▼
                 ┌─────────────┐
                 │ APNs / FCM  │
                 └─────────────┘

╔═══════════════════════════════════════════════════════════════════════════╗
║  ĐẶC TÍNH HỆ THỐNG                                                        ║
║  • Consistency : eventual, LWW theo timestamp (server-authoritative)      ║
║  • Delivery    : at-most-once (pub/sub) — domain tự chữa sau 30s          ║
║  • Recovery    : mất toàn bộ hot cache → tự hồi hoàn toàn trong 30s       ║
║  • CAP         : AP — degrade gracefully, không bao giờ sập toàn cục      ║
║  • Bottleneck  : fanout 13.4M msg/s (không phải write 334K/s)             ║
║  • Nút thắt kế tiếp: nếu ×10 → geo-scoped subscription (mục 16.3)         ║
╚═══════════════════════════════════════════════════════════════════════════╝
```

---

## 22. Cách trình bày trong 45 phút

```
  ⏱ TIMELINE — bám sát, đừng để cháy giờ ở phần đầu
  ┌────────┬────────────────────────────────────────────────────────────┐
  │ 0–5'   │ CLARIFY + REQUIREMENTS                                     │
  │  ████  │ • Hỏi 5-7 câu có mục đích, chốt giả định lên bảng          │
  │        │ • ⭐ NÓI TO: "Đây là bài fanout, không phải geo search"    │
  │        │ • Viết FR/NFR gọn — đừng liệt kê 15 dòng                   │
  ├────────┼────────────────────────────────────────────────────────────┤
  │ 5–10'  │ SCALE ESTIMATION                                           │
  │  ████  │ • Làm số TRƯỚC MẶT interviewer, đừng đọc thuộc lòng        │
  │        │ • Chốt 2 con số: 334K writes/s và 13.4M fanout/s           │
  │        │ • Chỉ ra ngay: "con số thứ hai mới định hình kiến trúc"    │
  ├────────┼────────────────────────────────────────────────────────────┤
  │ 10–15' │ API + DATA MODEL                                           │
  │  ████  │ • WebSocket vs polling — nêu trade-off, chọn, giải thích   │
  │        │ • Redis schema + TTL trick + Cassandra partition key       │
  ├────────┼────────────────────────────────────────────────────────────┤
  │ 15–30' │ ⭐ HIGH-LEVEL DESIGN + 2 FLOWS (phần dài nhất)             │
  │ ██████ │ • Vẽ diagram từng box, giải thích LÝ DO khi vẽ tới         │
  │ ██████ │ • Đi qua location update flow (đánh số ❶❷❸)               │
  │        │ • Đi qua query flow                                        │
  │        │ • Mốc 30': hỏi "anh muốn em đi sâu phần nào?"              │
  ├────────┼────────────────────────────────────────────────────────────┤
  │ 30–40' │ DEEP DIVE (theo hướng interviewer lái)                     │
  │  ████  │ Kịch bản hay gặp:                                          │
  │        │  A. Pub/sub scaling & hot channel → mục 16, 23             │
  │        │  B. "Nếu là người lạ thì sao?" → geo index deep dive       │
  │        │  C. Privacy → mục 14 (trilateration là điểm sáng)          │
  │        │  D. Failure → mục 18                                       │
  │        │ Nếu interviewer im lặng: CHỦ ĐỘNG nêu failure scenarios    │
  ├────────┼────────────────────────────────────────────────────────────┤
  │ 40–45' │ WRAP-UP                                                    │
  │   ██   │ • Tóm tắt 3 trade-off chính đã chọn                        │
  │        │ • "Nếu có thêm thời gian em sẽ bàn: multi-region,          │
  │        │    geo-scoped subscription, cost optimization"             │
  │        │ • Hỏi lại interviewer 1 câu về hệ thống thật của họ        │
  └────────┴────────────────────────────────────────────────────────────┘
```

### 22.1 Nguyên tắc vàng

```
  ✅ NÊN                                  ❌ TRÁNH
  ─────────────────────────────────────   ────────────────────────────────
  Luôn nêu 2 phương án → chọn 1 → nói     Nói "em dùng Kafka" mà không
  lý do và cái mình đánh đổi              giải thích vì sao không Redis

  Chủ động nêu bottleneck trước khi        Chờ interviewer chỉ ra lỗi
  bị hỏi ("chỗ này sẽ sập nếu...")

  Vẽ diagram TRƯỚC, nói SAU               Nói 5 phút rồi mới vẽ

  Nói số cụ thể (100K conn/server)        Nói "nhiều server"

  Thừa nhận không biết + đề xuất cách      Bịa ra thông số
  tìm hiểu ("em sẽ benchmark để chốt")

  Kiểm tra thời gian & hỏi hướng đi        Nói một mạch 30 phút
```

### 22.2 Ba câu nói tạo ấn tượng Staff-level

1. *"334K writes/s là chuyện nhỏ. Con số định hình kiến trúc là 13.4M fanout messages/s."*
2. *"Nếu mất toàn bộ location cache, hệ thống tự hồi trong 30 giây — chính đặc tính này cho phép em dùng in-memory store làm source of truth."*
3. *"Em cố ý chọn at-most-once. Nâng lên at-least-once là over-engineering cho một domain tự chữa sau 30 giây."*

---

## 23. Common Follow-up Questions

### ❓ Q1: "Sao không dùng Redis GEO / GEOSEARCH cho core flow?"

> `GEOSEARCH` tìm trong **toàn bộ** tập điểm — hữu ích khi ứng viên là hàng triệu người lạ. Với bạn bè, tập ứng viên chỉ ~400 người và ta **đã biết trước danh sách**. `MGET` 400 key (1 round-trip) + 400 phép Haversine (~20 µs) rẻ hơn nhiều, và không phải maintain một geo index bị cập nhật 334K lần/giây — mỗi lần cập nhật vị trí trong sorted set là một `ZADD` phải reposition phần tử.
>
> Em sẽ dùng Redis GEO ngay nếu bài toán đổi thành "nearby strangers".

### ❓ Q2: "User có 100K followers (celebrity) thì sao?"

```
   FANOUT-ON-WRITE (mặc định)          FANOUT-ON-READ (celebrity)
   ┌──────────────────────────┐        ┌──────────────────────────┐
   │  Celeb publish 1 lần     │        │  Celeb KHÔNG publish     │
   │       │                  │        │       │                  │
   │       ▼ 100K messages ⚠  │        │       ▼ chỉ ghi cache    │
   │  ████████████████████    │        │  ┌─────────┐             │
   │  → hot channel           │        │  │loc:celeb│             │
   │  → 1 shard Redis chết    │        │  └────▲────┘             │
   │                          │        │       │ pull mỗi 30s     │
   │                          │        │  followers tự đọc        │
   └──────────────────────────┘        └──────────────────────────┘
   Tốt khi: friends < ngưỡng           Tốt khi: followers > ngưỡng
```

> Fanout-on-write của họ tạo 100K messages mỗi 30 giây → hot channel làm nghẽn nguyên một shard Redis. Giải pháp: **hybrid**, giống Twitter timeline. Với account vượt ngưỡng (~5K–10K followers), chuyển sang **fanout-on-read**: celebrity không publish, chỉ ghi location cache; follower định kỳ pull. Ngưỡng chuyển đổi nên configurable và theo dõi bằng metric `hot_channel.subscribers`.
>
> Trade-off: follower nhận update chậm hơn (30s thay vì ~1s) — chấp nhận được vì với celebrity, tính "real-time" ít quan trọng hơn.

### ❓ Q3: "Nếu yêu cầu latency < 1s và KHÔNG được mất message?"

> Phải đổi Redis Pub/Sub sang **Redis Streams** hoặc **Kafka với partition per user-group**, cộng client ACK + dedupe theo `(userId, ts)`.
>
> Chi phí phải trả — em nêu rõ để thấy vì sao ban đầu không chọn:
> - Consumer offset management cho 10M consumer là bài toán vận hành lớn.
> - Streams giữ message trong memory → tăng RAM đáng kể (Pub/Sub không giữ gì).
> - Latency **tăng** nhẹ vì có thêm persistence + ack round-trip.
> - Cần xử lý consumer lag, poison message, retry policy.
>
> Nếu chỉ cần latency < 1s (không cần durability), giải pháp rẻ hơn nhiều: giảm update interval xuống 10s và tối ưu bounding-box filter — không đổi kiến trúc.

### ❓ Q4: "Làm sao biết user offline nếu WebSocket đứt mà không kịp gửi close frame?"

> Hai lớp phòng thủ:
> 1. **Heartbeat**: ping mỗi 30s, server đóng session sau khi miss 2 chu kỳ (~60-90s).
> 2. **TTL 600s trên location cache** — lưới an toàn tầng dữ liệu. Kể cả khi session registry bị lỗi, key vẫn tự hết hạn và user biến mất khỏi map.
>
> Thiết kế này có tính chất tốt: hai cơ chế độc lập nhau, không cần đồng bộ.

### ❓ Q5: "Đo khoảng cách theo đường đi thực tế thay vì đường chim bay?"

> Cần routing engine (OSRM, Valhalla, Google Routes API). Không thể tính cho mọi cặp — 13.4M lần/s gọi routing là bất khả thi về cả chi phí lẫn latency.
>
> Giải pháp: **lazy evaluation**. Hiển thị Haversine mặc định trên danh sách; chỉ gọi routing khi user **tap vào một người bạn cụ thể**. Cache kết quả routing 5 phút theo cặp (origin_grid, dest_grid) đã snap về lưới 200m để tăng hit rate.

### ❓ Q6: "Test hệ thống này thế nào?"

> - **Load test**: traffic generator phải mô phỏng phân phối bạn bè **power-law** (một số user có 5000 bạn), không phải uniform 400. Test với uniform sẽ bỏ sót hot channel — lỗi phổ biến.
> - **Chaos engineering**: kill pub/sub shard, kill 20% WS server, inject network partition giữa region, tăng Cassandra latency.
> - **Shadow traffic**: mirror 1% traffic thật sang cluster mới trước khi ramp.
> - **Soak test**: chạy 48h để phát hiện memory leak trong subscription registry (rất dễ leak khi client disconnect bất thường).
> - **Correctness test**: property-based test cho Haversine + bounding box (đảm bảo bbox không bao giờ false-negative — nếu bbox loại nhầm một cặp thực sự trong bán kính thì đó là bug nghiêm trọng).

### ❓ Q7: "Nếu user đổi tần suất update xuống 5 giây thì sao?"

> QPS ×6 = 2M writes/s, fanout = 80M msg/s. Redis Pub/Sub cluster sẽ cần ×6 số shard. Ở mức này em sẽ bắt buộc phải áp dụng **geo-scoped subscription** (mục 16.3) để cắt 80-90% fanout, và cân nhắc chuyển tầng fanout sang service tự viết bằng Netty/Rust thay vì Redis Pub/Sub để kiểm soát tốt hơn memory và backpressure.
>
> Nhưng câu hỏi đầu tiên em sẽ hỏi lại product: **có thật sự cần 5 giây không?** Với bán kính 8km, người đi bộ mất 1 giờ để đi hết bán kính. Update 5 giây không tạo ra giá trị người dùng tương xứng với chi phí ×6.

### ❓ Q8: "Cost optimization — hệ thống này tốn bao nhiêu?"

```
  Ước lượng thô (AWS-like pricing, chỉ để thảo luận):
  ┌────────────────────────┬──────────────────────────────────┐
  │ 200 WS servers         │ c6g.4xlarge × 200 ≈ $70K/tháng   │
  │ Redis location 20 shard│ r6g.2xlarge × 40 ≈ $30K/tháng    │
  │ Redis Pub/Sub cluster  │ r6g.4xlarge × 60 ≈ $90K/tháng ⚠  │
  │ Kafka 30 brokers       │ ≈ $25K/tháng                     │
  │ Cassandra 100 nodes    │ ≈ $80K/tháng (220TB/năm)         │
  │ Egress bandwidth       │ ≈ $50-100K/tháng ⚠ (thay đổi lớn)│
  ├────────────────────────┼──────────────────────────────────┤
  │ TỔNG                   │ ≈ $350-400K/tháng ≈ $4-5M/năm    │
  └────────────────────────┴──────────────────────────────────┘

  Đòn bẩy tiết kiệm lớn nhất, theo thứ tự:
   1. Giảm tần suất update khi user đứng yên     → cắt ~40% mọi thứ
   2. Geo-scoped subscription                    → cắt ~80% pub/sub tier
   3. Cassandra TTL 30 ngày thay vì 90           → cắt ~60% storage
   4. Binary protocol (protobuf) thay JSON       → cắt ~50% bandwidth
```

### ❓ Q9: "Vì sao subscribe cả bạn bè đang ở xa? Không lãng phí à?"

> Có lãng phí — khoảng 90% message bị drop. Nhưng đây là **đánh đổi có chủ đích**:
>
> Nếu chỉ subscribe người đang ở gần, ta sẽ không bao giờ biết khi một người bạn ở xa **tiến lại gần** — vì ta không nhận message của họ để mà biết. Muốn giải quyết, phải có một service riêng theo dõi vùng địa lý và điều phối subscribe/unsubscribe động, cộng thêm race condition khi qua ranh giới vùng.
>
> Ở v1, em chấp nhận 13.4M msg/s nội bộ (message 40B, đi trong datacenter, không tốn egress) để giữ kiến trúc đơn giản. Khi scale ×10, em sẽ chuyển sang geo-scoped subscription — và lúc đó đã có metric để chứng minh nó đáng.

### ❓ Q10: "Nếu Anthropic/Meta muốn thêm 'nearby strangers' vào cùng hệ thống?"

> Đây là **bài toán khác hẳn**, cần thêm một tầng mới chứ không sửa tầng cũ:
>
> ```
>   Nearby FRIENDS (đã có)          Nearby STRANGERS (thêm mới)
>   ┌────────────────────┐          ┌────────────────────────────┐
>   │ Pub/Sub fanout     │          │ Redis GEO / S2 cell index  │
>   │ 400 ứng viên       │          │ hàng triệu ứng viên        │
>   │ push-based         │          │ pull-based (query on demand)│
>   │ real-time          │          │ chấp nhận stale 1-2 phút   │
>   └────────────────────┘          └────────────────────────────┘
>            └──────────── dùng chung ────────────┘
>                  location cache + Kafka stream
> ```
>
> Tầng mới: consumer riêng đọc Kafka → ghi vào Redis GEO shard theo city/S2 cell level 10. Query `GEOSEARCH` khi user mở tab "Discover". Privacy phải chặt hơn nhiều: **bắt buộc quantize khoảng cách** để chống trilateration, và opt-in riêng biệt với opt-in của nearby friends.

---

## 📌 Phụ lục: Checklist tự đánh giá

```
  Trước khi vào phòng phỏng vấn, tự hỏi mình có giải thích được:
  ☐ Vì sao đây là bài fanout chứ không phải geospatial search?
  ☐ Con số 13.4M msg/s đến từ đâu?
  ☐ Vì sao TTL 600s là một thiết kế, không chỉ là dọn rác?
  ☐ Vì sao phải subscribe cả bạn bè ở xa?
  ☐ Vì sao in-process cache là bắt buộc ở tầng fanout?
  ☐ Vì sao bounding box trước Haversine?
  ☐ Vì sao Kafka nằm giữa WS server và Cassandra?
  ☐ Vì sao dám dùng Redis làm source of truth cho vị trí?
  ☐ Trilateration attack là gì và chống thế nào?
  ☐ Hysteresis giải quyết vấn đề gì trong notification?
  ☐ Celebrity problem xử lý ra sao?
  ☐ Graceful drain khi deploy WS server?
```

---

*Tài liệu này thiết kế để đọc lại nhiều lần. Lần 1 đọc hết; lần 2 chỉ đọc diagram; lần 3 chỉ đọc phần "vì sao".*
# System Design, Done Right
* Learn to design systems that serve millions of people. Work through requirements, APIs, architecture, and the trade-offs behind each decision with engineers who build them.
  <img width="1372" height="666" alt="image" src="https://github.com/user-attachments/assets/6d6567e3-6f8a-424f-8578-5027573404f8" />

## BUILT FOR THE WORK YOU DO
* 01 Software engineers - Beginner to senior, with a focus on the decisions mid-level engineers face.
* 02 AI engineers - Design the services and data systems your AI features depend on.
* 03 Technical leads - Review architecture and explain the trade-offs to your team.
* 04 Product managers - Connect product requirements to technical choices.

  <img width="1367" height="197" alt="image" src="https://github.com/user-attachments/assets/716b0a89-36fc-422b-b6b2-aaf195633508" />

# OUR APPROACH
# The 5-Step Interview Framework
* Follow one newsfeed design from the first requirement to the final trade-off.

## 01 Requirements - Functional & Non-Functional
  * Requirements
    * Start with what people need from a newsfeed: publish a post, follow someone, and see their latest updates. Then agree on the scale and response times.
    * Functional, Non-Functional, Constraints, Scope
    * What users can do
      * ✓ Create text, image, and video posts
      * ✓ Follow and unfollow people
      * ✓ Read a reverse chronological feed
      * ✓ Like and comment on posts
    * What the system must support
      * ✓ 500 million daily active users
      * ✓ 99.999% availability target
      * ✓ Feed loads in 1 to 2 seconds
      * ✓ Updates visible within 1 to 2 seconds

    <img width="1295" height="560" alt="image" src="https://github.com/user-attachments/assets/3993b773-4be4-494d-98ed-ac42d5dcd12a" />

## 02 - Capacity Estimation - Back-of-envelope math
* Capacity Estimation
  * Estimate how much traffic the feed must handle. The gap between writes and reads explains why we build feeds ahead of time and cache them.
  * DAU QPS Storage Bandwidth
  * Daily active users 500M
  * 10% publish one post each day 50M posts/day
  * Average post writes ≈ 579/second
  * 100 posts read per user each day 50B post reads/day
  * Average post reads ≈ 579K/second
  * Media storage at the assumed mix ≈ 216 TB/day
  
  <img width="1295" height="377" alt="image" src="https://github.com/user-attachments/assets/a54edf02-3803-4a02-885c-42236f9d1acd" />

## 03 API Design - Define the contract
* API Design
  * Give each user action a clear endpoint. Posts store text or a media URL; feed responses return a page of posts with a cursor for the next page.
  * REST gRPC Pagination Auth
  * POST /v1/posts Create a post with text or a media URL
  * POST /v1/follow Follow a user: followerId + followeeId
  * GET /v1/feeds/{userId} Read the timeline with cursor-based pagination
  * POST /v1/comments Add a comment to a post
  
  <img width="912" height="316" alt="image" src="https://github.com/user-attachments/assets/01262b04-7517-4b49-b53a-d41ecab9cae9" />

## 04 - High-Level Design - Draw the architecture
  * High-Level Design
    * Follow a post from the API to your followers’ feeds. Background workers build timelines, a cache serves reads, and the CDN delivers media.
    * Load Balancer Cache Message Queue CDN
  <img width="1275" height="852" alt="image" src="https://github.com/user-attachments/assets/7df2d5f8-b6a0-4752-b174-7f526931e627" />
  
  <img width="1282" height="862" alt="image" src="https://github.com/user-attachments/assets/af36c089-c126-4f50-9c40-09fd9f3286a6" />
  
  <img width="1266" height="851" alt="image" src="https://github.com/user-attachments/assets/1f1aa3f9-a9b7-49a4-86e2-8486254d14da" />
  
  <img width="1260" height="856" alt="image" src="https://github.com/user-attachments/assets/abd2b740-8f62-4188-8938-6ec6d93ced2e" />

## 05 Deep Dive - Bottlenecks & trade-offs
 * Deep Dive
  * Now test the design against its hardest cases: a celebrity posts, the cache misses, or a worker fails halfway through fan-out.
  * Sharding Replication Caching Strategy Fault Tolerance
  * Celebrity fan-out - Compare pushing posts to every follower with fetching high-fan-out posts when a feed is read.
  * Cache misses - Read the stored timeline when a feed is missing from cache, then repopulate it.
  * Queue retries - Use post IDs to avoid duplicate feed entries when a worker retries a job.
  * Reliable event delivery - Commit the post and an outbox event together. A relay retries queue delivery so a saved post is not lost between the database and queue.
  
  <img width="1256" height="272" alt="image" src="https://github.com/user-attachments/assets/ae9b92ec-83b6-4162-a605-ed5b29d6f075" />


## YOUR LEARNING PATH
* Inside the masterclass.
  * 19 sections, 225 videos, and 14 articles. Work through complete designs, then revisit the fundamentals in the appendices.
* 11 hours of system design.
  * Video lessons, diagrams, and worked examples for system design interviews.

* 01 Introduction
  * 1 video · 12 min
  * * ▷ Framework for System Design Interviews 12:14
* 02 Design Instagram Newsfeed
  * 25 videos · 1 article · 54 min
  * Design Instagram Newsfeed Article
  * ▷ Functional Requirements 1:12
  * ▷ Non-Functional Requirements 2:01
  * ▷ Capacity Estimation - Introduction 0:30
  * ▷ Capacity Estimation - Why should you do capacity estimation? 4:34
  * ▷ Capacity Estimation - DAU/MAU 0:27
  * ▷ Capacity Estimation - Throughput 2:45
  * ▷ Capacity Estimation - Storage 2:03
  * ▷ Capacity Estimation - Memory 0:29
  * ▷ Capacity Estimation - Network Bandwidth 2:43
  * ▷ API Design - Create a Text Post 2:03
  * ▷ API Design - Create an Image / Video Post 2:27
  * ▷ API Design - Like / Comment on a Post 1:28
  * ▷ API Design - Follow / Unfollow another User 1:14
  * ▷ API Design - Read the NewsFeed (aka Timeline) 1:20
  * ▷ High Level Design - Follow / Unfollow another User 1:44
  * ▷ High Level Design - Create a Text Post 2:59
  * ▷ High Level Design - Create a Text Post (Continued) 2:40
  * ▷ High Level Design - Create an Image / Video Post 3:59
  * ▷ High Level Design - Read the NewsFeed (aka Timeline) 1:48
  * ▷ High Level Design - Comment on a Post 1:23
  * ▷ High Level Design - Like on a Post 1:53
  * ▷ Deep Dive Insights - Database Selection 4:48
  * ▷ Deep Dive Insights - Data Modeling 4:07
  * ▷ Deep Dive Insights - Pre-Signed URLs 1:38
  * ▷ Deep Dive Insights - Media Processing 1:31
* 03 Design Youtube/Netflix
  16 videos · 1 article · 38 min
  Design Youtube/Netflix
  Article
  ▷
  Deciding Requirements - Functional Requirements
  0:53
  ▷
  Deciding Requirements - Non-Functional Requirements
  2:02
  ▷
  Capacity Estimation - DAU / MAU
  0:16
  ▷
  Capacity Estimation - Throughput
  1:22
  ▷
  Capacity Estimation - Storage
  0:52
  ▷
  Capacity Estimation - Memory
  0:53
  ▷
  Capacity Estimation - Network Bandwidth
  2:56
  ▷
  API Design - Upload Content
  5:06
  ▷
  API Design - Stream Content
  4:11
  ▷
  High Level Design - Upload Content
  1:17
  ▷
  High Level Design - Upload Content (Continued)
  3:36
  ▷
  High Level Design - Content Processor Workflow Engine
  5:41
  ▷
  High Level Design - Stream Content
  2:43
  ▷
  Deep Dive Insights - Database Selection
  2:28
  ▷
  Deep Dive Insights - Data Modeling
  1:49
  ▷
  Deep Dive Insights - HLS Encoding
  2:05
* 04  Design TinyURL
  24 videos · 1 article · 39 min
  +
  ▤
  Design TinyURL
  Article
  ▷
  Introduction - What is a Tiny URL Service?
  0:40
  ▷
  Introduction - Why do we need a Tiny URL Service?
  1:01
  ▷
  Deciding Requirements - Functional Requirements
  1:08
  ▷
  Deciding Requirements - Non Functional Requirements
  1:15
  ▷
  Capacity Estimation - DAU/MAU
  0:57
  ▷
  Capacity Estimation - Throughput
  1:35
  ▷
  Capacity Estimation - Storage
  1:02
  ▷
  Capacity Estimation - Memory
  0:47
  ▷
  Capacity Estimation - Network Bandwidth
  1:47
  ▷
  API Design - Generate a Short URL
  2:08
  ▷
  API Design - Get Long URL back
  1:10
  ▷
  High Level Design - Generate Short URL
  1:36
  ▷
  High Level Design - Problem: Collisions
  1:17
  ▷
  High Level Design - Approach 1: Random String Generation
  1:15
  ▷
  HLD - Approach 2: Random String Generation using LongURL
  1:49
  ▷
  High Level Design - Approach 3: Check DB for Collisions
  2:29
  ▷
  High Level Design - Approach 4: Lets Keep Counters
  2:23
  ▷
  High Level Design - Approach 4 (Continued): Zookeeper
  1:09
  ▷
  High Level Design - Approach 4 (Continued): Base 62 Encoding
  4:31
  ▷
  HLD - Approach 4 (Continued): Final Design Diagram
  1:56
  ▷
  High Level Design - Get Long URL
  1:56
  ▷
  Deep Dive Insights - Database Selection
  1:19
  ▷
  Deep Dive Insights - Data Modeling
  1:53
  ▷
  Deep Dive Insights - Redirection from Short URL
  1:50
* 05 Design Rate Limiter
  20 videos · 1 article · 63 min
  +
  ▤
  Design Rate Limiter
  Article
  ▷
  Introduction - Analogy
  1:35
  ▷
  Introduction - What is a Rate Limiter?
  0:40
  ▷
  Introduction - Why do we need a Rate Limiter?
  1:10
  ▷
  Deciding Requirements - Functional Requirements
  1:04
  ▷
  Deciding Requirements - Non-Functional Requirements
  1:26
  ▷
  Capacity Estimation - DAU / MAU
  0:53
  ▷
  Capacity Estimation - Throughput
  0:42
  ▷
  Capacity Estimation - Storage & Memory
  3:06
  ▷
  Capacity Estimation - Network Bandwidth
  1:20
  ▷
  High Level Design - Placement of Rate Limiter
  4:01
  ▷
  High Level Design - Basic High Level Design Flow
  1:33
  ▷
  High Level Design - Storing Request Counters
  2:02
  ▷
  High Level Design - Storing Rate Limiter Rules
  2:36
  ▷
  Deep Dive Insights - Rate limiting Algorithms
  0:35
  ▷
  Deep Dive Insights - Token Bucket Algorithm
  8:23
  ▷
  Deep Dive Insights - Leaky Bucket Algorithm
  7:10
  ▷
  Deep Dive Insights - Fixed Window Counter Algorithm
  4:53
  ▷
  Deep Dive Insights - Sliding Window Log Algorithm
  8:50
  ▷
  Deep Dive Insights - Sliding Window Counter Algorithm
  7:31
  ▷
  Deep Dive Insights - Handling Race Condition
  3:13
* 06 Design Whatsapp
  22 videos · 1 article · 58 min
  +
  ▤
  Design Whatsapp
  Article
  ▷
  Deciding Requirements - Functional Requirements
  1:29
  ▷
  Deciding Requirements - Non-Functional Requirements
  0:57
  ▷
  Capacity Estimation - DAU / MAU
  0:41
  ▷
  Capacity Estimation - Throughput
  3:01
  ▷
  Capacity Estimation - Storage
  1:34
  ▷
  Capacity Estimation - Memory
  0:42
  ▷
  Capacity Estimation - Network Bandwidth
  1:05
  ▷
  API Design - 1:1 Messaging
  4:43
  ▷
  API Design - Message Status
  1:33
  ▷
  API Design - Online Status
  2:53
  ▷
  API Design - Group Messages
  1:53
  ▷
  High Level Design - How is Websocket Connection established?
  4:50
  ▷
  High Level Design - 1:1 Messaging
  1:47
  ▷
  High Level Design - 1:1 Messaging - Offline Client
  3:27
  ▷
  High Level Design - 1:1 Messaging - Final Design
  1:35
  ▷
  High Level Design - 1:1 Messaging (Image, Video, Document)
  4:05
  ▷
  High Level Design - Message Status
  5:31
  ▷
  High Level Design - Online Status
  2:46
  ▷
  High Level Design - Group Messages
  3:05
  ▷
  Deep Dive Insights - Database Selection
  3:40
  ▷
  Deep Dive Insights - Data Modeling
  4:16
  ▷
  Deep Dive Insights - End to End Encryption
  2:11
* 07 Design Search System
  17 videos · 1 article · 57 min
  +
  ▤
  Design Search System
  Article
  ▷
  Deciding Requirements - Functional Requirements
  2:44
  ▷
  Deciding Requirements - Non-Functional Requirements
  4:46
  ▷
  Capacity Estimation - DAU / MAU
  2:11
  ▷
  Capacity Estimation - Throughput
  2:26
  ▷
  Capacity Estimation - Storage
  2:43
  ▷
  Capacity Estimation - Memory
  2:19
  ▷
  Capacity Estimation - Network Bandwidth
  3:39
  ▷
  API Design - Search
  3:03
  ▷
  High Level Design - Search (Suboptimal)
  2:48
  ▷
  High Level Design - Search (Indexing)
  2:50
  ▷
  High Level Design - How to Support Fuzzy Search?
  3:21
  ▷
  High Level Design - Search (Ranking)
  4:18
  ▷
  High Level Design - Search (Final Design)
  4:14
  ▷
  Deep Dive Insights - Database Selection
  5:42
  ▷
  Deep Dive Insights - Data Modeling
  3:32
  ▷
  Deep Dive Insights - Query Correction Service
  5:01
  ▷
  Deep Dive Insights - Elastic Search
  1:52
* 08   Design Airbnb
  20 videos · 1 article · 58 min
  +
  ▤
  Design Airbnb
  Article
  ▷
  Deciding Requirements - Functional Requirements
  1:42
  ▷
  Deciding Requirements - Non-Functional Requirements
  1:09
  ▷
  Capacity Estimation - DAU / MAU
  0:52
  ▷
  Capacity Estimation - Throughput
  2:22
  ▷
  Capacity Estimation - Storage
  2:07
  ▷
  Capacity Estimation - Memory
  0:33
  ▷
  Capacity Estimation - Network Bandwidth
  3:39
  ▷
  API Design - Add Property (Property Owner)
  2:23
  ▷
  API Design - View Bookings (Property Owner)
  2:33
  ▷
  API Design: Search Properties (Guest)
  2:18
  ▷
  API Design - View Property (Guest)
  1:48
  ▷
  API Design - Book Property (Guest)
  6:19
  ▷
  High Level Design - Add / Update Property (Property Owner)
  4:57
  ▷
  High Level Design - Search Properties (Guest)
  4:57
  ▷
  High Level Design - View Property (Guest)
  1:40
  ▷
  High level Design - Book Property
  3:45
  ▷
  High Level Design - View Bookings
  0:55
  ▷
  Deep Dive Insights - Database Selection
  3:53
  ▷
  Deep Dive Insights - Data Modeling
  3:11
  ▷
  Deep Dive Insights - Handling Concurrent Bookings
  6:36
* 09 Design Notification System
  20 videos · 69 min
  +
  ▷
  Introduction - What is a Notification System?
  1:35
  ▷
  Introduction - Why do we need a Notification System?
  2:08
  ▷
  Deciding Requirements - Functional Requirements
  3:33
  ▷
  Deciding Requirements - Non-Functional Requirements
  5:35
  ▷
  Capacity Estimation - DAU / MAU
  2:24
  ▷
  Capacity Estimation - Throughput
  3:31
  ▷
  Capacity Estimation - Storage
  3:30
  ▷
  Capacity Estimation - Memory
  0:41
  ▷
  Capacity Estimation - Network/Bandwidth
  1:59
  ▷
  API Design - Send Notification
  3:29
  ▷
  High Level Design - Basic High Level Flow
  10:20
  ▷
  High Level Design - Problems with Basic High Level Design
  4:12
  ▷
  High Level Design - Validation and Prioritization
  1:54
  ▷
  High Level Design - Rate Limiting Notifications
  1:15
  ▷
  High Level Design-Adjusting to User Preferences
  2:55
  ▷
  High Level Design- Handling different types of Notifications
  4:31
  ▷
  High Level Design Reorganizing services
  4:06
  ▷
  High Level Design- Decoupling
  5:39
  ▷
  Deep Dive Insights: Database Selection
  3:14
  ▷
  Deep Dive Insights-Database Modeling
  2:56
* 10 Design Distributed logging
  11 videos · 39 min
  +
  ▷
  Introduction
  3:47
  ▷
  Deciding Requirements - Functional Requirements
  3:42
  ▷
  Deciding Requirements - Non Functional Requirements
  3:36
  ▷
  High Level Design -Client Request and Correlation ID
  1:15
  ▷
  High Level Design -Collecting Logs on each Service
  2:08
  ▷
  High Level Design - Kafka for buffering
  2:19
  ▷
  High Level Design - Processing with Flink
  4:14
  ▷
  High Level Design - Storage Backends
  5:21
  ▷
  High Level Design - Query and Dashboards
  3:47
  ▷
  Deep Dive Insights- Protobuf and Aro Serialization
  3:59
  ▷
  Deep Dive Insights- Flink
  4:51
* 11 Design OTP Service
  1 video · 42 min
  +
  ▷
  OTP Service System Design
  42:00
* 12 Appendix - The Ultimate System Design Template
  11 videos · 1 article · 18 min
  +
  ▤
  The System Design Template
  Article
  ▷
  Client & Server
  1:40
  ▷
  Database
  2:47
  ▷
  Vertical vs Horizontal Scaling
  1:57
  ▷
  Load Balancer
  1:42
  ▷
  Database Sharding
  1:14
  ▷
  Database Replication
  0:59
  ▷
  Cache
  1:45
  ▷
  Content Delivery Network (CDN)
  1:49
  ▷
  Monolith & Microservice
  1:31
  ▷
  Message Queue
  1:38
  ▷
  API Gateway
  0:59
* 13 Appendix - Design Goals Buzzwords
  5 videos · 1 article · 7 min
  +
  ▤
  Prerequisites - Design Goals
  Article
  ▷
  Introduction
  0:27
  ▷
  Scalability
  1:22
  ▷
  Availability
  0:59
  ▷
  Consistency - Strong / Eventual
  2:38
  ▷
  Fault Tolerance / No SPOF
  1:43
* 14 Appendix - Networking Buzzwords
  9 videos · 1 article · 11 min
  +
  ▤
  Prerequisites - Networking Buzzwords
  Article
  ▷
  IP Address
  1:31
  ▷
  DNS - Domain Name Service
  1:30
  ▷
  Client & Server
  1:37
  ▷
  Protocols - Introduction
  0:34
  ▷
  Protocols - TCP
  0:42
  ▷
  Protocols - UDP
  1:24
  ▷
  Protocols - HTTP
  0:33
  ▷
  Protocols - Websocket
  0:51
  ▷
  Forward Proxy & Reverse Proxy
  2:05
* 15 Appendix - Communication Buzzwords
  5 videos · 1 article · 8 min
  +
  ▤
  Prerequisites - Communication Buzzwords
  Article
  ▷
  Introduction
  0:47
  ▷
  GraphQL
  1:41
  ▷
  gRPC
  1:43
  ▷
  Message Queues
  2:18
  ▷
  Rest API
  1:04
* 16 Appendix - Database & Storage Buzzwords
  7 videos · 1 article · 13 min
  +
  ▤
  Prerequisites - Database & Storage Buzzwords
  Article
  ▷
  Introduction
  0:35
  ▷
  Relational Database / SQL Database
  1:28
  ▷
  Non-Relational Database / NoSQL
  3:03
  ▷
  SQL vs NoSQL
  3:02
  ▷
  Object Storage
  0:57
  ▷
  Cache
  2:18
  ▷
  CDN - Content Delivery Network
  1:35
* 17 Appendix - Caching Deep Dives
  4 videos · 1 article · 17 min
  +
  ▤
  Prerequisites - Caching Deep Dive
  Article
  ▷
  Read Caching Strategies
  3:17
  ▷
  Write Caching Strategies
  2:19
  ▷
  Read Cache Strategies - Pros and Cons
  4:23
  ▷
  Write Cache Strategies - Pros and Cons
  6:32
* 18 Appendix - Extra Buzzwords
  2 videos · 1 article · 8 min
  +
  ▤
  Prerequisites - Extra Buzzwords
  Article
  ▷
  Cloud Computing
  4:20
  ▷
  Logging & Monitoring
  3:28
  19
  Common FAQs
  5 videos · 55 min
  +
  ▷
  Database Indexing
  11:28
  ▷
  Why should you do capacity estimation?
  4:34
  ▷
  Apache Kafka Event Streaming
  7:23
  ▷
  Beginners guide to Graph QL
  15:56
  ▷
  Consistent Hashing
  15:20

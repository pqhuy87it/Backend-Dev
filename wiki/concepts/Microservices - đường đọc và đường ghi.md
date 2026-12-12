---
address: c-000005
type: concept
title: "Microservices - đường đọc và đường ghi"
created: 2026-12-02
updated: 2026-12-02
status: developing
tags:
  - concept
  - microservices
  - architecture
domain: "Kiến trúc Microservices"
complexity: intermediate
aliases:
  - Read path và write path
  - Bản đồ Microservices
related:
  - "[[wiki/concepts/Idempotency xuyên tầng|Idempotency xuyên tầng]]"
  - "[[wiki/concepts/Fail-open và Fail-closed|Fail-open và Fail-closed]]"
  - "[[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng trong ghi chú]]"
sources:
  - "[[khái niệm Microservices]]"
  - "[[Giao tiếp Microservices (gRPC, HTTP)]]"
  - "[[Distributed N+1 Problem]]"
  - "[[Data Composition, Graceful Degradation & Luồng Async Saga - Idempotency]]"
  - "[[Message Broker: Kafka, RabbitMQ]]"
claim_ids:
  - clm-ms-bounded-context
  - clm-ms-db-per-service
  - clm-ms-eventual-consistency
  - clm-ms-complexity-moves
  - clm-ms-rest-grpc-split
  - clm-ms-grpc-l4-lb
  - clm-ms-n1-internal-ddos
  - clm-ms-batching
  - clm-ms-batch-hashmap
  - clm-ms-batch-api-contract
  - clm-ms-async-offload
  - clm-ms-fanout
  - clm-ms-consumer-group-limit
  - clm-ms-denormalize-kafka
---

# Microservices: đường đọc và đường ghi

Đặt năm ghi chú về microservices cạnh nhau thì thấy chúng chia thành hai họ bài toán, sinh ra từ cùng một tiền đề. Các đoạn có nhãn **Tổng hợp** là kết luận rút ra khi đặt các ghi chú cạnh nhau, chưa có nguồn đối chiếu độc lập.

## Gốc chung: Database-per-Service

- Service được tách theo ranh giới nghiệp vụ (Bounded Context), không theo tầng kỹ thuật ([[khái niệm Microservices]]).
- Một service không được kết nối thẳng vào database của service khác để `SELECT` hay `JOIN` ([[khái niệm Microservices]]).
- Mất ACID giữa các service buộc phải chấp nhận Eventual Consistency và viết Saga ([[khái niệm Microservices]]).
- Độ phức tạp không biến mất mà chuyển từ code ra hạ tầng mạng; vì vậy ghi chú khuyên bắt đầu bằng Modular Monolith ([[khái niệm Microservices]]).

**Tổng hợp:** Database-per-Service lấy đi hai thứ: `JOIN` và transaction ACID. Mất `JOIN` sinh ra các bài toán của **đường đọc** (N+1 phân tán, gom dữ liệu). Mất ACID sinh ra các bài toán của **đường ghi** (Saga, idempotency). Hai cái giá này cũng là lý do thực tế cho lời khuyên "Monolith First".

## Đường đọc: đồng bộ và gom dữ liệu

- REST cho traffic North-South từ client, gRPC cho traffic East-West giữa các service nội bộ ([[Giao tiếp Microservices (gRPC, HTTP)]]).
- gRPC chạy trên kết nối HTTP/2 sống lâu, nên load balancer tầng L4 dồn mọi request vào một instance; cần L7 hoặc cân bằng tải phía client ([[Giao tiếp Microservices (gRPC, HTTP)]]).
- Gọi N lệnh nhỏ sang service khác có thể làm sập service đích như một cuộc DDoS nội bộ ([[Distributed N+1 Problem]]).
- Batching gom N lệnh gọi thành một lệnh chứa danh sách ID. Kết quả được ghép bằng Hash Map, không dùng vòng lặp lồng nhau. Mọi API lấy theo ID nên có bản Batch ngay từ khi thiết kế ([[Distributed N+1 Problem]]).

**Tổng hợp: checklist cho một lệnh gọi liên service.** Mỗi lệnh gọi đồng bộ cần ba quyết định độc lập, lấy từ ba ghi chú khác nhau:

1. Timeout bao nhiêu, có circuit breaker không ([[Giao tiếp Microservices (gRPC, HTTP)]]).
2. Khi phụ thuộc lỗi thì fail-open hay fail-closed: xem [[wiki/concepts/Fail-open và Fail-closed|Fail-open và Fail-closed]].
3. Có gom thành batch được không ([[Distributed N+1 Problem]]).

## Đường ghi: bất đồng bộ

- Tác vụ không cần phản hồi ngay (gửi email xác nhận, cộng điểm thưởng) nên chuyển sang xử lý qua Message Broker ([[Giao tiếp Microservices (gRPC, HTTP)]]).
- Broker cho phép thêm consumer mới mà không phải sửa code của producer ([[Message Broker: Kafka, RabbitMQ]]).
- Trong một Consumer Group của Kafka, mỗi partition chỉ giao cho tối đa một consumer ([[Message Broker: Kafka, RabbitMQ]]).
- Saga và giao dịch bù trừ cần idempotency vì broker giao at-least-once: xem [[wiki/concepts/Idempotency xuyên tầng|Idempotency xuyên tầng]].

**Tổng hợp:** vì mỗi partition chỉ có một consumer trong group, số consumer chạy song song hữu ích bị giới hạn bởi số partition. Ngoài ra, ghi chú Saga nói Saga chạy qua "Kafka hoặc RabbitMQ", còn ghi chú Message Broker xếp Async Saga vào nhóm nên chọn Kafka. Hai câu không mâu thuẫn hẳn, nhưng chưa ghi chú nào nêu tiêu chí chọn broker cho Saga.

## Cầu nối: phi chuẩn hóa qua Kafka

- Với màn hình tải cao, `Order Service` lưu bản sao `user_name` và `user_avatar`, đồng bộ ngầm qua Kafka khi user đổi tên, để bỏ hẳn lệnh gọi liên service ([[Distributed N+1 Problem]]).

**Tổng hợp:** phi chuẩn hóa chuyển chi phí từ lúc đọc (nhiều lệnh gọi mạng) sang lúc ghi (đồng bộ bất đồng bộ). Cái giá là eventual consistency. Consumer đồng bộ bản sao phải idempotent và chịu được sự kiện đến sai thứ tự ([[wiki/concepts/Idempotency xuyên tầng|Idempotency xuyên tầng]]).

## Liên quan

- [[wiki/concepts/Idempotency xuyên tầng|Idempotency xuyên tầng]]
- [[wiki/concepts/Fail-open và Fail-closed|Fail-open và Fail-closed]]
- [[index|Wiki index]]

# Premier Nuts API Gateway (`pn-api-gateway`)

Cổng API trung tâm (Spring Cloud Gateway WebMvc) tiếp nhận toàn bộ yêu cầu từ Frontend (`pn-fe-erp`), xử lý CORS tập trung (hỗ trợ cả `localhost` và mạng LAN) và định tuyến đến các backend microservices.

## Cổng Mạng & Định Tuyến
- **Port**: `9000`
- `/actuator/identity/**` → `pn-identity` (`:9001`)
- `/actuator/hrm/**` → `pn-hrm` (`:9002`)
- `/api/v1/hrm/**`, `/api/v1/banks/**` → `pn-hrm` (`:9002`)
- `/api/v1/**` → `pn-identity` (`:9001`)

## Khởi Chạy
```powershell
.\mvnw.cmd spring-boot:run
```

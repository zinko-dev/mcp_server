# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

- `initialize`: 
```
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
        "protocolVersion": "2025-11-25",
        "capabilities": {},
        "clientInfo": {
            "name": "curl-client",
            "version": "1.0"
        }
    }
}'
```
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:02:20 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

- `notifications/initialized`: 
```
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
}'
```
```
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 18:10:34 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

- `tools/list`: 
```
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list",
    "params": {}
}'
```
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:20:04 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}} 
```

- `tools/call`: 
```
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
        "name": "ping",
        "arguments": {}
    }
}'
```
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:28:54 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:  
В ответе `tools/list` есть инструмент `ping`. В его `inputSchema` указано `"type": "object"` и `"properties": {}`.  
Нужные аргументы указывались бы в поле `properties`, а это поле пустое, поэтому я передаю пустой объект `arguments: {}`.

## 6. Поиск аудитории на localhost

- Вывод тестов:  

До реализации: 
```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... 
  test_all_clubs (test_lookup.LookupTests.test_all_clubs) (club_id='orbit') ... ERROR
  test_all_clubs (test_lookup.LookupTests.test_all_clubs) (club_id='rook') ... ERROR
  test_all_clubs (test_lookup.LookupTests.test_all_clubs) (club_id='prism') ... ERROR
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ERROR
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ERROR
test_ping (test_ping.PingTests.test_ping) ... ok

[Много NotImplementedError]

FAILED (errors=5)
```
После реализации:
```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

- Список инструментов после регистрации поиска: видно, что присутствуют оба инструмента
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:54:34 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

- Мои вызовы для `orbit` и `ORBIT` и оба результата:
```
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
        "name": "lookup_club_room",
        "arguments": {
            "club_id": "orbit"
        }
    }
}'
```
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:59:58 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
```
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {
        "name": "lookup_club_room",
        "arguments": {
            "club_id": "ORBIT"
        }
    }
}'
```
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:00:54 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```


## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
```
docker build -t club-mcp-server .
docker run -d --name club-mcp-server -p 127.0.0.1:8000:8000 club-mcp-server
```

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:  
Я собираю и запускаю на своем ноутбуке через WSL2.
```
docker ps

CONTAINER ID   IMAGE             COMMAND                  CREATED          STATUS          PORTS                      NAMES
fa4d947d9ebf   club-mcp-server   "python server.py --…"   30 seconds ago   Up 29 seconds   127.0.0.1:8000->8000/tcp   club-mcp-server
```
```
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
        "protocolVersion": "2025-11-25",
        "capabilities": {},
        "clientInfo": {
            "name": "curl-client",
            "version": "1.0"
        }
    }
}'

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:27:53 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
```
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
}'

HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 19:27:58 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
```
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list",
    "params": {}
}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:28:04 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
```
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
        "name": "lookup_club_room",
        "arguments": {
            "club_id": "orbit"
        }
    }
}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:28:30 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

# Отчет по ДЗ 5

Я нарешал на **10**

## 4. Готовый инструмент на localhost

- `initialize`: 
```powershell
curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d '{\"jsonrpc\": \"2.0\", \"id\": 1, \"method\": \"initialize\", \"params\": {\"protocolVersion\": \"2025-11-25\", \"capabilities\": {}, \"clientInfo\": {\"name\": \"curl-client\", \"version\": \"1.0\"}}}'
```
ответ: 
```http
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 15:46:54 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

- `notifications/initialized`: 
```powershell
curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d '{\"jsonrpc\": \"2.0\", \"method\": \"notifications/initialized\"}'
```
ответ: 
```http
HTTP/1.1 202 Accepted
date: Thu, 17 Dec 2026 15:49:17 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`: 
```powershell
curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d '{\"jsonrpc\": \"2.0\", \"id\": 2, \"method\": \"tools/list\", \"params\": {}}'
```
ответ: 
```http
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 15:49:44 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

- `tools/call`: 
```powershell
curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d '{\"jsonrpc\": \"2.0\", \"id\": 3, \"method\": \"tools/call\", \"params\": {\"name\": \"ping\", \"arguments\": {}}}'
```

ответ: 
```http
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 15:51:49 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```


- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:
Я посмотрел на поля `type`, `properties` и наличие списка `required`внутри `inputSchema` у инструмента `ping` (`{"properties": {}, "type": "object", "title": "pingArguments"}`). Так как `properties` пустой и обязательных параметров (`required`) нет, инструмент не принимает аргументов, поэтому при вызове `tools/call` в `"arguments"` был передан пустой объект `{}`.


## 6. Поиск аудитории на localhost

- Вывод тестов:
```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.002s

OK
```

- Список инструментов после регистрации поиска:
```powershell
curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d '{\"jsonrpc\": \"2.0\", \"id\": 2, \"method\": \"tools/list\", \"params\": {}}'
```
Ответ:
```http
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 16:27:19 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

- Мои вызовы для `orbit` и `ORBIT` и оба результата:
1. Вызов для `orbit`:
```powershell
curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d '{\"jsonrpc\": \"2.0\", \"id\": 3, \"method\": \"tools/call\", \"params\": {\"name\": \"lookup_club_room\", \"arguments\": {\"club_id\": \"orbit\"}}}'
```
Ответ:
```http
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 16:30:17 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

2. Вызов для `ORBIT`:
```powershell
curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d '{\"jsonrpc\": \"2.0\", \"id\": 3, \"method\": \"tools/call\", \"params\": {\"name\": \"lookup_club_room\", \"arguments\": {\"club_id\": \"ORBIT\"}}}'
```

Ответ:
```http
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 16:31:00 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

- Мои команды сборки и запуска (локально в Docker Desktop):
```powershell
docker build -t mcp-clubs .
docker run -d --name mcp-server -p 127.0.0.1:8000:8000 mcp-clubs
```

- Мой `Dockerfile`:
```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
```powershell
PS C:\Users\0\mcp_server\starter> docker ps
CONTAINER ID   IMAGE       COMMAND                  CREATED         STATUS         PORTS                      NAMES
fa17dd6d1cc2   mcp-clubs   "python server.py --…"   4 minutes ago   Up 4 minutes   127.0.0.1:8000->8000/tcp   mcp-server

PS C:\Users\0\mcp_server\starter> curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d '{\"jsonrpc\": \"2.0\", \"id\": 2, \"method\": \"tools/list\", \"params\": {}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 07:59:45 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

PS C:\Users\0\mcp_server\starter> curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d '{\"jsonrpc\": \"2.0\", \"id\": 3, \"method\": \"tools/call\", \"params\": {\"name\": \"lookup_club_room\", \"arguments\": {\"club_id\": \"orbit\"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 08:01:12 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
``` 

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
Собственный консольный MCP-клиент на Python (`mcp` SDK + `openai` SDK) с локальной моделью `qwen2.5:3b` через Ollama (`http://127.0.0`), подключённый по протоколу MCP Streamable HTTP к Docker-контейнеру на `http://127.0.0.1:8000/mcp`
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
```text
Вопрос: Где встречается клуб с идентификатором orbit?

Вызов инструмента: lookup_club_room
Аргументы: {"club_id": "orbit"}
Результат инструмента: Б-204

Ответ ассистента: Клуб с идентификатором "orbit" встречается в комнате B-204.
```

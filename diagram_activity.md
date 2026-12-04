# Activity-діаграма процесу «Відправка та доставка повідомлення»

```mermaid
flowchart TD
    subgraph Client ["Client — Відправник"]
        Start(["Початок"]) --> SendMsg[/"Send signal: sendMessage(chatId, payload)"/]
        Accept400>"Accept event: 400 Bad Request"] --> End400(["Кінець: Відхилено 400"])
        Accept403>"Accept event: 403 Forbidden"] --> End403(["Кінець: Заборонено 403"])
        Accept500>"Accept event: 500 Internal Error"] --> End500(["Кінець: Помилка сервера 500"])
        Accept200>"Accept event: 200 OK (messageId)"] --> ShowDelivered["Позначити повідомлення як доставлене"]
        ShowDelivered --> End200(["Кінець: Доставлено 200"])
    end

    subgraph TCPServer ["TCPServer"]
        AcceptMsg>"Accept event: прийом фрейму від сесії userId"] --> CheckLen{"Довжина payload <= 1000?"}
        CheckLen -->|Ні| CheckSpam{"Довжина payload > 5000?"}
        CheckSpam -->|Так| CallAudit["Викликати logSuspiciousActivity"]
        CheckSpam -->|Ні| Send400[/"Send signal: 400 Bad Request"/]
        CallAudit --> Send400
        Send400 -.-> Accept400

        CheckLen -->|Так| CallAccess["Запит verifyUserAccess"]
        CheckAccess{"accessStatus == true?"}
        CheckAccess -->|Ні| Send403[/"Send signal: 403 Forbidden"/]
        Send403 -.-> Accept403

        CheckAccess -->|Так| ForkDB[["Fork: паралельна обробка в БД"]]
        JoinDB[["Join: синхронізація операцій БД"]] --> CheckDB{"Транзакція БД успішна?"}
        CheckDB -->|Ні| Send500[/"Send signal: 500 Internal Error"/]
        Send500 -.-> Accept500

        CheckDB -->|Так| CheckOnline{"Є інші активні учасники?"}
        CheckOnline -->|Так| SendPush[/"Send signal (async): pushEvent(messageId, userId, payload)"/]
        SendPush --> Send200[/"Send signal: 200 OK (messageId)"/]
        CheckOnline -->|Ні| Send200
        Send200 -.-> Accept200
    end

    subgraph Database ["Database"]
        CallAccess --> QueryAccess["Перевірка прав доступу в БД"]
        QueryAccess --> CheckAccess
        ForkDB --> InsertMsg["insertMessage: запис повідомлення та генерація messageId"]
        ForkDB --> UpdateRoom["updateRoomActivity: оновлення лічильника непрочитаних"]
        InsertMsg --> JoinDB
        UpdateRoom --> JoinDB
    end

    subgraph OtherClients ["OtherClients — Отримувачі"]
        AcceptPush>"Accept event: pushEvent (без очікування ACK сервером)"] --> RenderChat["Оновити історію повідомлень у UI"]
        RenderChat --> EndPush(["Кінець гілки отримувача"])
    end

    SendMsg -.-> AcceptMsg
    SendPush -.-> AcceptPush
```
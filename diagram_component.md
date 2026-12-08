# Компонентна діаграма системи EchoLink (Component Diagram)

```mermaid
flowchart TB
    subgraph EchoLinkSystem ["Межа системи EchoLink"]
        subgraph ClientSide ["UI та клієнтський рівень (Client)"]
            ConsoleTUI["ConsoleTUI<br/>(Інтерфейс терміналу)"]
            ClientNet["ClientNetworkAdapter<br/>(TCP-клієнт та слухач подій)"]
            IClientNet(("«provided»<br/>IClientSession"))

            ConsoleTUI -.->|"«required»"| IClientNet
            ClientNet --- IClientNet
        end

        subgraph ServerSide ["Backend-сервер EchoLink (C++ Server)"]
            subgraph APILayer ["API / Transport Layer"]
                TCPGateway["TCPGateway<br/>(Обробка TCP-фреймів)"]
                SessionMgr["SessionManager<br/>(Контекст сесії userId)"]
                ITCP(("«provided»<br/>ITCPProtocol"))
                ISess(("«provided»<br/>ISessionContext"))

                TCPGateway --- ITCP
                SessionMgr --- ISess
                TCPGateway -.->|"«required»"| ISess
            end

            subgraph ServiceLayer ["Application Services Layer"]
                AuthSvc["AuthService<br/>(Автентифікація)"]
                ChatSvc["ChatService<br/>(Кімнати та права доступу)"]
                MsgSvc["MessageService<br/>(Обробка та розсилка)"]
                AuditSvc["SecurityAuditService<br/>(Журнал інцидентів)"]

                IAuth(("«provided»<br/>IAuthService"))
                IChat(("«provided»<br/>IChatAccess"))
                IMsg(("«provided»<br/>IMessageService"))
                IAudit(("«provided»<br/>ISecurityAudit"))

                AuthSvc --- IAuth
                ChatSvc --- IChat
                MsgSvc --- IMsg
                AuditSvc --- IAudit
            end

            subgraph DataAccessLayer ["Data Access Layer (Repositories)"]
                UserRepo["UserRepository"]
                ChatRepo["ChatRepository"]
                MsgRepo["MessageRepository"]
                AuditRepo["AuditRepository"]

                IUserRepo(("«provided»<br/>IUserRepository"))
                IChatRepo(("«provided»<br/>IChatRepository"))
                IMsgRepo(("«provided»<br/>IMessageRepository"))
                IAuditRepo(("«provided»<br/>IAuditRepository"))

                UserRepo --- IUserRepo
                ChatRepo --- IChatRepo
                MsgRepo --- IMsgRepo
                AuditRepo --- IAuditRepo
            end
        end

        subgraph DatabaseLayer ["Database Layer"]
            PostgresDB[("PostgreSQL DB<br/>(User, ChatRoom, Message, AuditLog)")]
            ISQL(("«provided»<br/>IPostgreSQLConnection"))

            PostgresDB --- ISQL
        end
    end

    subgraph ExternalSystems ["Зовнішні інтеграції (поза межами EchoLink)"]
        OAuthExt["OAuth2 / Identity Provider<br/>(Зовнішня верифікація акаунтів)"]
        EmailExt["SMTP / Security Alert API<br/>(Зовнішні алерти безпеки)"]
        IOAuth(("«provided»<br/>IOAuth2Verify"))
        IEmail(("«provided»<br/>IAlertDelivery"))

        OAuthExt --- IOAuth
        EmailExt --- IEmail
    end

    %% Міжрівневі залежності (Required)
    ClientNet -.->|"«required»"| ITCP
    TCPGateway -.->|"«required»"| IAuth
    TCPGateway -.->|"«required»"| IMsg
    TCPGateway -.->|"«required»"| IAudit

    MsgSvc -.->|"«required»"| IChat
    MsgSvc -.->|"«required» (async pushEvent)"| IClientNet

    AuthSvc -.->|"«required»"| IUserRepo
    ChatSvc -.->|"«required»"| IChatRepo
    MsgSvc -.->|"«required»"| IMsgRepo
    MsgSvc -.->|"«required»"| IChatRepo
    AuditSvc -.->|"«required»"| IAuditRepo

    UserRepo -.->|"«required»"| ISQL
    ChatRepo -.->|"«required»"| ISQL
    MsgRepo -.->|"«required»"| ISQL
    AuditRepo -.->|"«required»"| ISQL

    %% Залежності від зовнішніх систем
    AuthSvc -.->|"«required»"| IOAuth
    AuditSvc -.->|"«required»"| IEmail
```
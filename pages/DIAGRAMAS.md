# Diagramas

Os diagramas abaixo mostram o sistema em 28/12/2026. As imagens de 2023 ficam no fim de cada parte.

## Casos de uso

```mermaid
flowchart LR
  V([Quem não entrou])
  P([Quem entrou])
  A([Administração])
  E([Aparelho do ônibus])
  subgraph JardiNaHora
    C1(Ver o rastreio)
    C2(Ver a próxima viagem)
    C3(Entrar)
    C4(Ver os horários de cada dia)
    C5(Ler os avisos)
    C6(Ver o histórico)
    C7(Gerar relatório)
    C8(Registrar ocorrência)
    C9(Registrar viagens feitas)
    C10(Cadastrar veículo)
    C11(Dar e retirar acessos)
    C12(Enviar a posição)
  end
  V --> C1 & C2 & C3
  P --> C1 & C2 & C4 & C5 & C6
  A --> C7 & C8 & C9 & C10 & C11
  E --> C12
```

A administração também faz tudo o que faz quem entrou.

**Mudou desde 2023:** o rastreio abre sem entrar. "Cadastrar motorista" virou dar o acesso de motorista a quem já tem conta. O motorista não tem tela própria. O aviso no celular ainda não chega pelo painel.

<details>
  <summary>Imagem de 2023</summary>

  ![Diagrama de casos de uso de 2023: cliente, motorista, administrador e sistema embarcado](../assets/Diagrama%20de%20Casos%20de%20Uso%20-%20Diagrama%20de%20caso%20de%20uso%20(1).png)
</details>

## Atividades

### Entrar

```mermaid
flowchart TD
  I((Início)) --> Q{Como quer entrar?}
  Q -->|Sem entrar| M[Ver o rastreio]
  Q -->|Google| G[Confirmar no Google]
  G --> N{Tem conta?}
  N -->|Não| K[A conta é criada] --> D[Abrir o painel]
  N -->|Sim| D
  Q -->|E-mail e senha| S{A senha confere?}
  S -->|Sim| D
  S -->|Não| T{Errou 5 vezes?}
  T -->|Não| Q
  T -->|Sim| B[Esperar 15 minutos] --> Q
```

### Registrar uma ocorrência

```mermaid
flowchart TD
  I((Início)) --> T[Escolher: cancelar ou acrescentar viagens]
  T --> F[Informar dias, horas e motivo]
  F --> V[Conferir como o dia vai ficar]
  V --> O{Os dados estão certos?}
  O -->|Não| F
  O -->|Sim| R[Registrar]
  R --> H[Os horários mudam para todos]
  H --> U{Desfazer?}
  U -->|Sim| X[A ocorrência é apagada] --> Z((Fim))
  U -->|Não| Z
```

### Gerar um relatório

```mermaid
flowchart TD
  I((Início)) --> P[Escolher o período]
  P --> B[Ver viagens e quilômetros]
  B --> Q{Quer o PDF?}
  Q -->|Sim| D[Baixar o PDF] --> Z((Fim))
  Q -->|Não| Z
```

### Mostrar a posição

```mermaid
sequenceDiagram
  participant O as Aparelho do ônibus
  participant A as API
  participant P as Painel
  O->>A: Envia a posição, com a chave
  A->>A: Confere e guarda
  loop A cada 2 segundos
    P->>A: Pede a posição
    alt Recebida há até 30 segundos
      A-->>P: Posição e hora
    else Sem sinal
      A-->>P: Resposta vazia
    end
  end
```

**Mudou desde 2023:** cadastrar uma pessoa não passa mais por uma tela própria, e a pergunta sobre avisos no celular ainda não existe no painel.

<details>
  <summary>Imagem de 2023</summary>

  ![Diagrama de atividades de 2023: login, cadastros, relatório e ocorrência](../assets/Diagrama%20de%20Atividades%20(1).png)
</details>

## Classes

Só os dados principais. Os nomes são os do código da API.

```mermaid
classDiagram
  class User {
    username
    email
    password
    emailConfirmed
  }
  class UserRole {
    name: USER, DRIVER ou ADMIN
  }
  class Vehicle {
    type
    name
    plate
    passengers
    removedAt
  }
  class Travel {
    driver
    vehicle
    date
    startTime
    endTime
    distanceTraveled
    numberOfTrips
    removedAt
  }
  class Trip {
    route
  }
  class SpecialOccurrence {
    type: REMOVE ou ADD
    startDate
    endDate
    startTime
    endTime
    destination
    numberOfTrips
    reason
  }
  class EmbeddedSystem {
    gpsPosition
    gyroscopeSensor
    accelerometerSensor
    dataCollectionTime
  }
  class Notification {
    title
    message
    sendDate
    read
  }
  class DeviceToken {
    token
    latitude
    longitude
    notificationEnabled
  }
  User "*" --> "*" UserRole : tem
  EmbeddedSystem "*" --> "1" Vehicle : está em
  Notification "*" --> "0..1" User : vai para
  Notification "*" --> "0..1" Vehicle : fala de
  DeviceToken "*" --> "1" User : é de
```

| Classe | O que é |
| --- | --- |
| `Travel` | Viagens feitas em um dia. Guarda o nome do motorista e do veículo como texto, sem ligação com os cadastros |
| `Trip` | Percurso. O painel não usa |
| `SpecialOccurrence` | Ocorrência: viagens canceladas ou acrescentadas |
| `EmbeddedSystem` | Cada envio do aparelho do ônibus |
| `DeviceToken` | Celular que recebe avisos |

**Mudou desde 2023:** ônibus e van são um texto no veículo, não classes. Motorista e administrador são acessos. A ocorrência não se liga a uma viagem. O relatório é calculado na hora: a classe `Report` existe, mas não é usada.

<details>
  <summary>Imagem de 2023</summary>

  ![Diagrama de classes de 2023](../assets/Diagrama%20de%20Classes%20(2).png)
</details>

## Banco de dados

PostgreSQL. A estrutura completa está nas [migrações da API](https://github.com/JardiNaHora/backend/tree/development/src/main/resources/db/migration).

```mermaid
erDiagram
  tb_user ||--o{ user_role : tem
  tb_user_roles ||--o{ user_role : define
  tb_user ||--o{ tb_device_token : registra
  tb_user |o--o{ tb_notification : recebe
  tb_vehicle |o--o{ tb_notification : origina
  tb_vehicle ||--o{ tb_embedded_system : envia
  tb_user {
    uuid user_id PK
    varchar username
    varchar email
    varchar password
    boolean email_confirmed
  }
  tb_user_roles {
    bigint role_id PK
    varchar role_name
  }
  user_role {
    uuid user_id PK, FK
    bigint role_id PK, FK
  }
  tb_vehicle {
    uuid id PK
    varchar name
    varchar type
    varchar plate
    integer passengers
    timestamp removed_at
    bigint version
  }
  tb_embedded_system {
    uuid id PK
    uuid vehicle_id FK
    varchar gps_position
    double gyroscope_sensor
    double accelerometer_sensor
    timestamp data_collection_time
  }
  tb_notification {
    uuid id PK
    uuid user_id FK
    uuid vehicle_id FK
    varchar title
    varchar message
    timestamp send_date
    boolean is_read
  }
  tb_device_token {
    uuid device_token_id PK
    uuid user_id FK
    varchar token
    double latitude
    double longitude
    boolean notification_enabled
  }
  tb_travel {
    uuid id PK
    varchar driver
    varchar vehicle
    timestamp date
    timestamp start_time
    timestamp end_time
    integer distance_traveled
    integer number_of_trips
    timestamp removed_at
    bigint version
  }
  tb_special_occurrence {
    uuid id PK
    varchar type
    date start_date
    date end_date
    time start_time
    time end_time
    varchar destination
    integer number_of_trips
    varchar reason
  }
  tb_trip {
    uuid id PK
    varchar route
  }
  tb_report {
    uuid id PK
    timestamp generation_date
  }
```

`tb_travel`, `tb_special_occurrence`, `tb_trip` e `tb_report` não se ligam a outras tabelas. As duas últimas não são usadas pelo painel.

<details>
  <summary>Imagem de 2023</summary>

  ![Diagrama do banco de 2023](../assets/Diagrama%20Relacional%20do%20Banco%20de%20Dados%20(1).png)
</details>

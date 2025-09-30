
# Diagrama de Casos de Uso — SportBook
> Alcance inicial: Fútbol, Vóley y Pádel

```mermaid
flowchart LR
  %% ===== Actores =====
  user[Usuario]:::actor
  player[Jugador autenticado]:::actor

  %% ===== Sistema =====
  subgraph APP[SportBook — App de deportes]
    direction TB
    login(Iniciar sesión):::core

    ver(Ver eventos deportivos):::usecase
    crear(Crear evento deportivo):::usecase
    unirse(Unirse a evento):::usecase
    perfil(Configurar perfil por deporte):::usecase
    tacticas(Organizar tácticamente):::usecase

    %% Tácticas por deporte (scope inicial)
    subgraph tacticasDeporte[Deportes soportados]
      direction TB
      tact_fut(Tácticas de Fútbol):::usecase
      tact_vol(Tácticas de Vóley):::usecase
      tact_pad(Tácticas de Pádel):::usecase
    end

    %% Relaciones entre casos de uso
    tacticas -. «incluye» .-> tact_fut
    tacticas -. «incluye» .-> tact_vol
    tacticas -. «incluye» .-> tact_pad
  end

  %% ===== Relaciones actor -> casos de uso =====
  user -->|se autentica| login
  login --> player

  player --> ver
  player --> crear
  player --> unirse
  player --> perfil
  player --> tacticas

  %% ===== Estilos (colores de tu app) =====
  %% Cambiá estos hex a tu paleta si querés
  classDef actor fill:#ffffff,stroke:#FF6B00,stroke-width:2px,color:#222;
  classDef usecase fill:#E9FFF4,stroke:#00A878,stroke-width:2px,color:#083B2E;
  classDef core fill:#FFF3E9,stroke:#FF6B00,stroke-width:2px,color:#7A3B00;

  style APP fill:#F7FFFB,stroke:#00A878,stroke-width:1px,stroke-dasharray: 5 3;
  style tacticasDeporte fill:#FFFFFF,stroke:#00A878,stroke-width:1px,stroke-dasharray: 2 2;


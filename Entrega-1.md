flowchart LR
  %% === Actores ===
  A[👤 Visitante]:::actor
  J[🧑‍💻 Jugador (autenticado)]:::actor

  %% === Sistema ===
  subgraph S[Sistema: SportBook]
    V(Ver eventos deportivos):::use
    R(Registrarse):::use
    L(Iniciar sesión):::use
    C(Crear evento):::use
    U(Unirse a evento):::use
    P(Configurar perfil por deporte):::use
    T(Organizar tácticamente):::use

    subgraph D[Deportes soportados]
      F(Fútbol):::use
      VY(Vóley):::use
      PDL(Pádel):::use
    end
  end

  %% === Enlaces actor ↔ caso de uso ===
  A --> V
  A -.-> R
  A -.-> L

  J --> V
  J --> C
  J --> U
  J --> P
  J --> T

  %% === “Extiende por deporte” para tácticas ===
  T -. "<<extiende por deporte>>" .-> F
  T -. .-> VY
  T -. .-> PDL

  %% === Estilos para acercarnos a UML use-case ===
  classDef actor fill:#ffffff,stroke:#57606a,stroke-width:1px,color:#111;
  classDef use fill:#f6f8fa,stroke:#57606a,rx:30,ry:30,color:#111;

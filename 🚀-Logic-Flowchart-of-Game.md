
## 🚀 Logic Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Enter player names]
    B --> C[Enter number of rounds]
    C --> D{Rounds between 1 and 5?}
    D -- No --> C
    D -- Yes --> E[Display rules]
    E --> F[Randomly select a word]
    F --> G[Display jumbled word]
    G --> H[Accept player's guess]
    H --> I{QUIT entered?}
    I -- Yes --> M[Display final scores]
    I -- No --> J{Guess correct?}
    J -- Yes --> K[Award 1 point]
    J -- No --> L[Award 0 points]
    K --> N[Switch player and update scoreboard]
    L --> N
    N --> O{All turns completed?}
    O -- No --> F
    O -- Yes --> M
    M --> P[Declare winner or tie]
    P --> Q([End])
```

---
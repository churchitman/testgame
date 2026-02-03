```mermaid
  graph TD;
    A[User] -->|interacts with| B(Game Engine);
    B --> C[Render Graphics];
    B --> D[Handle Input];
    C --> E[Graphics Card];
    D --> F[UI System];
    F -->|displays on| G[Screen];
    B --> H[Sound Engine];
    H --> I[Speakers];
```
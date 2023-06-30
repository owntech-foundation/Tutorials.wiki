```mermaid
graph LR;  
  style ESC fill:#ED7D31, stroke:#000000;
  style Motor fill:#A5A5A5, stroke:#000000;
  style Battery fill:#4472C4, stroke:#000000;

  Battery --> |Provides power|ESC
  ESC --> |Control Speed|Motor["Electric Motor"]
```

## Select a motor
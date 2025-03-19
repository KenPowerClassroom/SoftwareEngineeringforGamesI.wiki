# Create a sequence diagram with mermaid 

## Participants
The participants or actors are rendered in left to right order of appearance in the diagram source text.

```
sequenceDiagram
  participant A
  actor Bob
  participant C
```

```mermaid
sequenceDiagram
  participant A
  actor Bob
  participant C

```

***

## Messages
```
sequenceDiagram
  participant A
  participant B
  participant C

  A->>B : Hello
  A-->>C: Welcome Back
  C -X A
```

```mermaid
sequenceDiagram
  participant A
  participant B
  participant C

  A->>B : Hello
  A-->>C: Welcome Back
  C -x A : Thanks

```

There are [more arrow types supported](https://mermaid.js.org/syntax/sequenceDiagram.html#messages)


***

# Activations

Activate/deactivate by putting a + or - after the arrow

```
sequenceDiagram
  participant A
  participant B
  participant C

  A->>B+ : Hello
  A<<-B- : response
  A-->>C: Welcome Back

```

```mermaid
sequenceDiagram
  participant A
  participant B
  participant C

  A->>+B : Hello
  B->>-A : response
  A-->>C: Welcome Back


```

***

## loops and decisions

```
sequenceDiagram

    loop each frame
        Game -->> Player : update
        Game -->> Game : render
    end
```

```mermaid
sequenceDiagram

    loop each frame
        Game -->> Player : update
        Game -->> Game : render
    end
```

```
sequenceDiagram

    opt ghost is active
        Game -->> ghost : update
    end

    alt normal game mode
        Game-->> ghost : chase player
    else power pill active
        Game-->> ghost : avoid player
end
```

```mermaid
sequenceDiagram

    opt ghost is active
        Game -->> ghost : update
    end

    alt normal game mode
        Game-->> ghost : chase player
    else power pill active
        Game-->> ghost : avoid player
end
```

***

## Create/destroy

```
sequenceDiagram
    Alice->>Bob: Hello Bob, how are you ?
    Bob->>Alice: Fine, thank you. And you?
    create participant Carl
    Alice->>Carl: Hi Carl!
    Carl ->> Bob : Where am I?
    destroy Carl
    Alice-xCarl: We are too many
    destroy Bob
    Bob->>Alice: I agree
```

```mermaid
sequenceDiagram
    Alice->>Bob: Hello Bob, how are you ?
    Bob->>Alice: Fine, thank you. And you?
    create participant Carl
    Alice->>Carl: Hi Carl!
    Carl ->> Bob : Where am I?
    destroy Carl
    Alice-xCarl: We are too many
    destroy Bob
    Bob->>Alice: I agree
```
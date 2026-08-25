# 見出し1
本文
## 見出し2
本文
1. 箇条書き1
1. 箇条書き2
1. 箇条書き3

- *箇条書き1（斜体）*
- **箇条書き2（太字）**
- ~箇条書き3~

```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal <|-- Monkey
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
      +String beakColor
      +swim()
      +quack()
    }
    class Fish{
      -int sizeInFeet
      -canEat()
    }
    class Zebra{
      +bool is_wild
      +run()
    }
    class Monkey{
      +bool is_wild
      +run()
    }    
```

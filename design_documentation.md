# Design Documentation

## Architecture Diagrams

### Three Tier Architecture Diagram
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/(Used)%20Three%20Tier%20Architecture%20Diagram.png)

### UML Diagrams
#### Early UML Diagram
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Early%20UML.png)

#### Final UML Diagram
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Final%20UML.png)

#### REST Navigation Diagram
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Navigation%20Diagram.png)

## Pseudocode

### Password Validation
```
if ((password contains [A-Z]) && (password contains [a-z]) && (password contains [0-9]) && ((password contains [! " # $ % & ' ( ) * + , - . / : ; < = > ? @ [ \ ] ^ _ ` { | } ~])) {
	password == valid;
}

else {
	password != valid;
}
```

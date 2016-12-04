# Design Documentation

## Architecture Diagrams

### Three Tier Architecture Diagram
![]( TeamPrimrose/static/resources/(Used) Three Tier Architecture Diagram.png )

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

## Decision Tables

## Control Diagrams
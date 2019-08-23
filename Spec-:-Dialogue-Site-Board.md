# Spec : Dialogue Site <-> Board
## Site -> Board
### Généralités
Lorsque le site arrive sur un module demandant l’intéraction avec la board, il lui envoi la demande sous forme de JSON.

```
{
    "module_id": string,
    "module_position": int
}
```

### Exemple
```
{
    "module_id": "29894sdj83ddfg986ddd3f3l",
    "module_position": 3
}
```

## Board -> Site
### Généralités
Une fois l'activité terminer, la board renvoi au site un json, lui indiquant la réussite ou l'échec du module.

```
{
    "module_id": string,
    "result": string
}
```

### Exemple
```
{
    "module_id": "29894sdj83ddfg986ddd3f3l",
    "result": "OK" | "KO"
}
```

## Timeout
### Généralités
Si le temps maximum est atteint, le site n'attend plus de réponse de la board et lui envoi ce json pour lui notifier d'arrêter le script du module en cours.
```
{
    "module_id": string,
    "result": timeout
}
```

### Exemple
```
{
    "module_id": "29894sdj83ddfg986ddd3f3l",
    "result": timeout
}
```
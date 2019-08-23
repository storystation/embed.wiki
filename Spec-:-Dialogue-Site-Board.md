# Spec : Dialogue Site <-> Board
## Site -> Board
### Généralités
Lorsque le site arrive sur un module demandant l’interaction avec la board, il lui envoi la demande sous forme de JSON.

```
{
    "module_position": int,
    "": 
}
```

### Exemple
```
{
    "module_position": 3,
    "": 
}
```

## Board -> Site
### Généralités
Une fois l'activité terminer, la board renvoi au site un json, lui indiquant la réussite ou l'échec du module.

```
{
    "result": string
}
```

### Exemple
```
{
    "result": "success" | "fail"
}
```

## Timeout
Si le temps maximum est atteint, le site n'attend plus de réponse de la board et lui envoi ce json pour lui notifier d'arrêter tous scripts en cours.
```
{
    "timeout": True
}
```
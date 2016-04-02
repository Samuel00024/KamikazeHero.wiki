AtaqueArma.cs
***
Un script componente del arma del **_jugador_** con el tag <Player>. 
Obtiene el objeto con el que está colisionando y lo destruye. En el futuro aplicará otros efectos.

codigo:

    void OnTriggerEnter(Collider col)
    {
        if (col.gameObject.tag != "Player")
        {
            Destroy(col.gameObject);
            Debug.Log("bum!");
        }
        else{
            Debug.Log("no tada");
        }
    }

No tiene entrada de parametros
***
## A mejorar:
1. Hacer que no use el tag <Player> si no que identifique a su dueño

### Actualmente usado en:
-Espada del pj en la escena nivelPrueba

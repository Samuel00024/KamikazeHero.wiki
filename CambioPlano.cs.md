CambioPlano.cs
***
Realiza una translación desde el punto de origen <posActual> a un punto final <posFinal> con una <velocidad>

### Entradas de variables:
`posActual`: Transform _**del objeto que hace la traslación**_. Es decir: si es el jugador el que hace el movimiento, se le pasa al jugador.
`posFinal`: Transform del punto final. Normalmente será un Empty en la posición final
`velocidad`: Velocidad a la que realiza el giro
`finalizador`: **Obsoleto** en false no se activa la traslación


codigo:

    void Start()
    {
        cambio = false;
    }

    // Update is called once per frame
    void Update()
    {
        if (cambio && !finalizador)
        {
            //posActual.position = Vector3.Lerp(posActual.position, posFinal.position, velocidad);
            posActual.rotation = Quaternion.Slerp(posActual.rotation, posFinal.rotation, velocidad);
            if(posActual.rotation == posFinal.rotation)cambio = false;
        }

    }


    void OnTriggerEnter(Collider other)
    {
        cambio = true;
    }
    


***
## A mejorar:
1. Quitar el uso de `finalizador`
2. Nombre más representativo para `posActual`

### Actualmente usado en:
- nivelPrueba
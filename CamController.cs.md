CamController.cs
***
Realiza una traveling de cámara en el menú principal. Tambien carga el nivel de prueba

### Entradas de variables:
`posActual`: posición en donde va a acabar la cámara.

`velocidad`: Velocidad a la que realiza el giro.

codigo:

    public Transform posActual;
    public float velocidad = 0.1f;

	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {

        transform.position = Vector3.Lerp(transform.position, posActual.position, velocidad);
        transform.rotation = Quaternion.Slerp(transform.rotation, posActual.rotation, velocidad);
	}

    public void setPoss (Transform poss)
    {
        posActual = poss;
    }
    public void startLevel()
    {
        Application.LoadLevel("nivelPrueba");
    }


***
## A mejorar:
1. Nombre más representativo para `posActual`
2. Hacer que recoja el nivel a cargar por variable publica

### Actualmente usado en:
- main
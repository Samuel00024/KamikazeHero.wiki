puntoParada.cs
***
Detiene al jugador

### Entradas de variables:

`miScript`: GameObjet que se va a detener al colisionar.

codigo:

    private PlayerController pc;
    public GameObject miScript;

    // Use this for initialization
    void Start () {
        pc = miScript.GetComponent<PlayerController>();
    }
	
	// Update is called once per frame
	void Update () {
	
	}
    void OnTriggerEnter(Collider other)
    {
        pc.speed = 0;
    }


***
## A mejorar:
1. Nombre más representativo para `miScript`

### Actualmente usado en:
- nivelPrueva
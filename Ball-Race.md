## 1. Ball movement
If our ball doesn't penetrete throgh terrain we must give him a colliders and rigidbody. 
Next in script create vector3 variable who will describe direction and second variable who will be stored rigidbody component. 
Now we can give some force to ball by using `rigidbody.AddForce();`
Also we must change direction when user press individual button.

```
var direction = Vector3.zero;  
var rigidbody = GetComponent<Rigidbody<();

public float Speed = 10f;
rigidbody.AddForce(direction * Speed);

if (Input.GetKey(KeyCode.W))   // 4 conditions depending on the button pressed
     direction = Vector3.forward;
```

## 2. Dynamic camera
First we must create empty transform object and assign object to track. This object is our ball. 
```
public Transform ObjectToTrack;
```
Use transform function `LookAt` to look on ball and add some offset because without this camera will be inside ball.
```
public Vector3 delta;
transform.position = ObjectToTrack.position + delta;
transform.LookAt(ObjectToTrack);
```
Now window will be shaking when player is moving. Change `Update` function to `FixedUpdate` function. 
To make camera more dynamic we are going to use `Lerp` function. Our objectToTrack.position with offset will be target position. 
In dynamic moments when ball will be really fast camera schould be close. So we must take into account the distance of the camera from the speed of the tracked object. First we must to know what velocity has ball. Now we can make the distance of the camera dependent on the speed of the player.

```
var targetPosition = ObjectToTrack.position + delta * (speed / 40f + 1f);
transform.position = Vector3.Lerp(transform.position, tragetPosition, Time.smoothDeltaTime * 2f);
var trackedRigidbody = ObjectToTrack.GetComponent<Rigidbody>();
var speed = trackedRigidbody.velocity.magnitude;
```

## 3. Crystals
Our crystal object will be rotating and will be tilted 45 degrees. Well we must use his `transform.rotation` and assign him `Quatrion Euler` function. 
```
transform.rotation = Quaterion.Euler(45f, Time.timeSinceLevelLoad * 60f, 45f);
```
If player touch a crystal he will be desactiveted, so we must turn off his renderer component and create "if" stetement that desactiveted crystal doesn't collid with player

```
private void OnTriggerEnter(Collider other) {
     if (other.name != „Sphere”) return;	
……
}

var audioSource = GetComponent<AudioSource>();
audioSource.Play();

var renderer = GetComponent<Renderer>():
renderer.enable = false;
publi bool Active = true;
if (!Active) return; 
Active false;
```

Now if we want to count crystals we must create text object. Next we are going to find all crystals object, count them and we are going to use Linq to check how many crystals are active. And finally  we assign this amont to text object.

```
public Text CrystalCounterText;

var crystals = FindObjectsOfType<Crystal>(); 
var crystalCounts = crystals.Lenght;
var crystalInactive = crystals.Count(crystal => !crystal.Active);

var text = crystalInactive + „ / „ + crystalCount;
CrystalCounterText.text = text;
```

We must assign this script to new canvas object we will run the script in the start function and when player will get the crystal we must find object with this script and update it. 
```
FindObjectOfType<GameController>().UpdateCrystalCounterText();
```

## 4. Countdown before takeoff
xxx

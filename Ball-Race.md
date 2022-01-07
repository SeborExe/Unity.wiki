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
xxx
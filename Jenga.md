## 1. Camera movement restriction
Camera will be moving on the semi-sphere so we must create two variables who will store information about axes and third with distance information.
```
float AxisX;
float AxixY;
public float distance = 30f;
```
Now we can take actuall info about mouse movement
```
float deltaX = Input.GetAxis(„Mouse X”);
float deltaY = Input.GetAxix(„Mouse Y”);
```
Add this info to mouse coordinates with speed variable.
```
AxisX += deltaY * speed;
AxisY += deltaX * speed;
```
Then we should calculate the new camera position. First, we will create an upward-pointing vector equal to the length of distance, then we will start to move it accordingly using a Quaterion made up of the variables AxisX and AxisY. And we must be sure that camera look on the center of screen.
```
transform.position = Quaterion.Euler(AxisX, AxisY, 0) * Vector3.up * distance;
transform.LookAt(Vector3.up * 5f);
```
Camera should move only when player has pushed correct mouse button. Well create `if` statement. Full code you should placed in function:
```
if (Input.GetMouseButton(1))
     SetCameraPosition();
```
If you want to limit camera movement "up-down" you should create if statement with axis limiter. The second way is to use `Mathf.Clamp` function. First param in this function is actual value, second is minimum value and third is maximum value.
```
if (AxisX > 0) AxisX = 0;
if (AxisX < -80f) AxisX = -90f;
//or
AxisX = Mathf.Clamp(AxisX, -85f, 0f);
```

## 2. Block physics
On the board we will have two typs of block. Normal and special. So we must create bool variable who describe that type. Also we create two variables who contains info about materials (about normal and special block materials because they are different). And of course we create variable with `if` statement who assign this material to block. But before that we need access to to renderer component:
```
public bool IsSpecial = false;
public Material NormalMaterial:
public Material SpecialMaterial;

var targetMaterial = IsSpecial ? SpecialMaterial : NormalMaterial; 
var renderer = GetComponent<Renderer>();
renderer.material = targetMaterial;
```
If the player clicks the block, he should start moving towards the camera. So we are going to use `OnMouseDrag` function. First we need to find camera position. Next we calculate force direction and we are adding force to block rigidbody component. But (this is important) we must normalize force direction, that is make its direction remain while the length is 1:
```
private void OnMouseDrag() {
     var cameraPosition = FindObjectOfType<Camera>().transform.position;
}
var direction = (cameraPosition – transform.position).normalized;
GetComponent<Rigidbody>().AddForce(direction * 60f);
```

## 3. GameController
First we should create big sphere trigger area. We are going to look if all basics blocks are outside of it and if all specials blocks are inside of it. 
Now we only create `Debug.Log` to check if everything is okey
```
public void OnTriggerExit(Collider other) {
     var block = other.GetComponent<Block>();
     if (block == null) return;
}
if (block.IsSpecial)
     Debug.Log(„porażka”);
Debug.Log(„Ciągnij dalej”);

Destroy(block.gameObject);
```
Now we are going to use Linq to check if all special blocks are inside our sphere area and if not we are show anouncement
```
public int CountBlocks(bool special) {
     return FindObjectOfType<Block>()
          .Where(block => block.IsSpecial == special)
          .Count();
}
else if (CountBlocks(false) == 1)
     Debug.Log(„win”);
```


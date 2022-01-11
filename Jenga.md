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

## 4. Countdown at the end of the game
After player will pull out all normal blocks game should wait some second and show correct announcement. If in this time any special block fell of the board this announcement will be something like: Loose!. 
Well we must create Text object and on the start set it visibility on false. Next we are going to create coroutine inside where we show correct announcement depend on `won` varaible. 
```
public Text TextComponent;
TextComponent.endabled = false;

IEnumerator EndGameCoroutine(bool won) {
     TextComponent.enabled = true;
     ...
     TextComponent.text = won ? „Wygrales” : „Przegrales”;
}
```
Next we should create new variable who store information about amount of special blocks and we are going to use Linq to describe how many block is special. 
And at the end when player pull out all normal blocks we show coundtown timer and after 5s we are looking if actual number of special blocks is equal to number special block at the beginning of the game (because during the countdown any special block could fell of. 
```
int NumberOfSpecialBlockAtTheBeginning;
NumberOfSpecialBlockAtTheBeginning = CountBlocks(special : true);

if (won) {
     for (int i=5, i >0; i++){
          TextComponent.text = i.ToString();
          yield return new WaitForSeconds(1f);
     }
if (NumberOfSpecialBlockAtTheBeginning != CountBlocks(special : true))
     won = false;
}
```

## 5. Block movement
During countdown player shouldn't has possibility to move any block. Well we can create new bool variable who describe this possibility and when player is clicking on block so in `OnMouseDrag` function we should check state of this variable. Also in countdown coroutine we must set this variable to false.
```
public bool IsPlaying = true;

if (FindObjectOfType<GameController>().IsPlaying == false)
     return;

IsPlaying = false;
if (IsPlaying == false)
     yield break;
```

## 6. Lightning
We can change lightings on Window/Lightnings/settings or pernamently for all scenes in script. 
```
RenderSetting.ambientLight = Color.white;
RenderSetting.ambientMode = UnityEngine.Rendering.AmbientMode.Flat;
```


# Classes
```c#
class Road()
```
Handles the environment

**Source Code:** [From Github with :heart: - Road.cs](https://github.com/selenecodes/traffic_simulation/blob/master/Assets/Scripts/Road.cs)

## Class variables

NonSerialized Publics (publics not accessible to the unity editor)
```c#
[System.NonSerialized]
public  int  std  =  10;

[System.NonSerialized]
public  List<float> carSpeeds  =  new  List<float>();

[System.NonSerialized]
public  int  carsFinishedTrack  =  0;
```
<hr>

Public options available in the unity editor
- `carPrefab`: The car object to use in this scene
- `carCount`: The amount of cars to spawn in the simulation
- `maxSpeed`: The maximum allowed road speed

```c#
public GameObject carPrefab;
public int carCount = 10;
public int maxSpeed = 100;
```
<hr>
Private class properties

```c#
private float  roadDensity = 30;
private System.Random  rnd = new  System.Random();
private List<Vector3> spawnLocations = new List<Vector3>();
private int currentCarCount = 0;
```
<hr>

## Methods
### `void Start()`
This function will be run at the start of the script call

#### Notes:
- `car count duplication (line 37)`: Create a variable currentCarCount so we can change it without affecting the unity options GUI
- `CoRoutine execution`: Spawn cars as a coroutine (a side-process so we can run the level in the meantime)
- `Application.runInBackground`: Disables unity from pausing when Unity loses window focus.


<details class="source"><summary>Source code</summary>

```c#
void  Start()
{
	Application.runInBackground = true;
	setSpawnLocations();

	// !NOTE: Create a variable currentCarCount so we can change it without the unity options GUI
	this.currentCarCount = this.carCount;
	
	// !NOTE: Spawn cars as a coroutine (a side-process so we can run the level in the meantime)
	StartCoroutine(spawnCars());
}
```
</details>

---
### `IEnumerator spawnCars()`
This method spawns the car at a spawnpoint defined in the `setSpawnLocations()` function

<details class="source"><summary>Source code</summary>

```c#
IEnumerator  spawnCars()
{
	for (int i = 0; i < this.currentCarCount; i++)
	{
		int r = rnd.Next(this.spawnLocations.Count);
		Vector3 spawnLocation = this.spawnLocations[r];
		
		if (Physics.OverlapSphere(spawnLocation, 20F).Length  <=  1) {
			GameObject car = Instantiate(carPrefab, spawnLocation, Quaternion.identity);
			car.GetComponent<Car>().lane = r;
		} else {
			// Run once every frame
			yield  return  new  WaitForSeconds(1/this.roadDensity);
			this.currentCarCount  +=  1;
		}
	}
}
```
</details>

---
### `public  void  saveData()`
Append the current run data to a .csv file

<details class="source"><summary>Source code</summary>

```c#
public  void  saveData() {
	Debug.Log("Saving data");

	StringBuilder csv =  new  StringBuilder();

	string newLine =  string.Format("{0},{1}", maxSpeed.ToString(), this.carSpeeds.Average().ToString());
	csv.AppendLine(newLine);

	File.AppendAllText(Directory.GetCurrentDirectory() +  "/Assets/Data/data_"  +  this.carCount  +  ".csv", csv.ToString());
	SceneManager.LoadScene(SceneManager.GetActiveScene().name);
}
```
</details>

---
### `void setSpawnLocations()`
Set the available spawn locations for the level

<details class="source"><summary>Source code</summary>

```c#
void  setSpawnLocations()
{
	float groundLevel = 0.5F;
	float startOfLevel = transform.position.x  + (transform.localScale.x  *  5);

	// Spawn location for the cars
	Vector3 midLane =  new  Vector3(startOfLevel, groundLevel, 0);
	this.spawnLocations.Add(midLane);
}
```
</details>
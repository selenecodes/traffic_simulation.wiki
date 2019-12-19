# Classes
```c#
class  Car()
```
Create an agent and set it up for Proximal Policy Optimization

**Source Code:** [From Github with :heart: - Car.cs](https://github.com/selenecodes/traffic_simulation/blob/master/Assets/Scripts/Car.cs)

## Class variables
`lane`: The lane the car is assigned at the start of the game.
> (for later multi-lane support)

```c#
[System.NonSerialized]
public  int  lane;
```
<hr>
Private class properties

```c#
private RigidBody rb;
private Road road;
private double initialSpeed;
private bool finishedCourse = false;
```
<hr>

## Methods
### `void Start()`
This function will be run at the start of the script call

<details class="source"><summary>Source code</summary>

```c#
void  Start()
{
	this.rb = GetComponent<Rigidbody>();

	this.road = GameObject.FindGameObjectWithTag("road").GetComponent<Road>();
	this.initialSpeed = CalculateInitialSpeed(this.road.maxSpeed);

	Vector3 initialVelocity = new  Vector3((float) -this.initialSpeed, 0, 0);
	this.rb.velocity = initialVelocity;

	InvokeRepeating("logCarSpeed", 1,1);
}
```
</details>

---

### `void logCarSpeed()`
Log the car speed by adding it to an array on `Road`

<details class="source"><summary>Source code</summary>

```c#
void logCarSpeed() {
	if (!this.finishedCourse) {
		this.road.carSpeeds.Add(this.rb.velocity.magnitude);
	}
}
```
</details>

---

### `void FixedUpdate()`
Frame-rate independent  [MonoBehaviour.FixedUpdate](https://docs.unity3d.com/ScriptReference/MonoBehaviour.FixedUpdate.html)  message for physics calculations.
[MonoBehaviour.FixedUpdate](https://docs.unity3d.com/ScriptReference/MonoBehaviour.FixedUpdate.html)  has the frequency of the physics system;

#### **See [docs.unity3d.com]([https://docs.unity3d.com/ScriptReference/MonoBehaviour.FixedUpdate.html](https://docs.unity3d.com/ScriptReference/MonoBehaviour.FixedUpdate.html)) for more info**

#### Notes:
- `distance -1`: A distance that is in it's initial value which either means that a car isn't in front or that other cars don't exist.

<details class="source"><summary>Source code</summary>

```c#
void  FixedUpdate()
{
	if (!finishedCourse && this.rb.position.x <= (this.road.transform.position.x - (this.road.transform.localScale.x * 5))) {
		this.finishedCourse  =  true;
		this.road.carsFinishedTrack++;

		Vector3 initialVelocity = new Vector3((float)-this.initialSpeed, 0, 0);
		this.rb.velocity = initialVelocity;
		
		if (this.road.carsFinishedTrack == this.road.carCount) {
			this.road.saveData();
		}
	}

	int carCount = GameObject.FindGameObjectsWithTag("car").Length;

	if (carCount > 1 && !finishedCourse) {
		float closestCarDistance = getClosestCarDistance();

		// !Note distance -1 means it's unset
		if (closestCarDistance != -1) {
			float brakingForce = CalculateVelocity(closestCarDistance);
			Vector3 velo = this.rb.velocity;
			
			this.rb.velocity = new Vector3(velo.x + brakingForce, 0, velo.z);
		} else {
			Vector3 initialVelocity = new Vector3((float)-this.initialSpeed, 0, 0);
			this.rb.velocity = initialVelocity;
		}
	}
}
```
</details>
 
---

### `getClosestCarDistance()`
This function gets the distance between the current car and the car in front of our current car (if there is a car in front of it at all)

<details class="source"><summary>Source code</summary>

```c#
float getClosestCarDistance() {
	GameObject[] cars = GameObject.FindGameObjectsWithTag("car");
	float minDistance = -1F;

	foreach (GameObject car in cars)
	{

		Car otherCarObject = car.GetComponent<Car>();
		Vector3 otherCar = car.transform.position;
		Vector3 thisCar = this.rb.transform.position;
		
		float angle = Vector3.Angle(thisCar, otherCar);

		if (thisCar.x > otherCar.x && this.lane == otherCarObject.lane) {
			float distance = System.Math.Abs(otherCar.x - thisCar.x);

			if (minDistance == -1F){
				minDistance = distance;
			} else if (distance < minDistance) {
				minDistance = distance;
			}
		}
	}
	return minDistance;
}

```
</details>

---

### `double CalculateInitialSpeed(int max)`
This function picks the starting (initial) speed for the `Car`

<details class="source"><summary>Source code</summary>

```c#
double CalculateInitialSpeed(int max) {
	int std = this.road.std; 
	int averageSpeed = max - std; 
	int minSpeed = max - (std * 2); 

	System.Random rand = new System.Random();

	double u1 = 1.0 - rand.NextDouble();
	double u2 = 1.0 - rand.NextDouble();
	double randStdNormal = System.Math.Sqrt(-2.0 * System.Math.Log(u1)) * System.Math.Sin(2.0 * System.Math.PI * u2);

	double randNormal = averageSpeed + std * randStdNormal;

	if (randNormal > max) {
		return max;
	} else if (randNormal < minSpeed) {
		return minSpeed;
	} else {
		return randNormal;
	}
}
```
</details>

---

### `private float CalculateVelocity(float distance)`
This function calculates the new velocity for a  `Car`

<details class="source"><summary>Source code</summary>

```c#
private float CalculateVelocity(float distance){
	int brakeDistance = 15;

	if (distance < brakeDistance) {
		Debug.DrawLine(this.rb.position, new Vector3(this.rb.position.x,10,this.rb.position.z), Color.red);
		return this.rb.velocity.sqrMagnitude / 250 *.8F;
	} else if (distance > 40 && this.rb.velocity.x > -this.road.maxSpeed) {
		return -5F;
	}
	return 0F;
}
```
</details>
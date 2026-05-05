# Terrain Processing (LevelTerrainCreator.cs)
This is the script that is responsible for drawing the editor window, as well as handling the users input.

## Selecting an Object or Terrain Data
We need something to generate the nav mesh on. This can be an object file exported directly from blender, or it can be a terrain file created in Unity.

```C#
    void OnGUI()
    {
        ...
        // 1. Use an ObjectField to drag and drop assets/select assets
        selectedGameObjectAsset = EditorGUILayout.ObjectField("Level Object", selectedGameObjectAsset, typeof(GameObject), false);

        GUILayout.Label("OR", EditorStyles.boldLabel);

        selectedTerrainAsset = EditorGUILayout.ObjectField("Level TerrainData", selectedTerrainAsset, typeof(TerrainData), false);
        ...
    {
}
```

## Processing the selected terrain
Once you select a terrain or object file, it stores it as the current selected asset. When you click `Import Into Scene` It will instantiate the object you have selected.
```C#
    void OnGUI()
    {
        ...
        if (GUILayout.Button("Import Into Scene"))
        {

            if (selectedGameObjectAsset != null)
            {
                //If the user imported an Object
                var assetToLoad = AssetDatabase.LoadAssetAtPath<GameObject>(assetPath);
                if (assetToLoad != null)
                {
                    // Instantiate the loaded GameObject
                    GameObject newGameObject = Instantiate(assetToLoad, Vector3.zero, Quaternion.identity);
                    CreateNavmesh(newGameObject);
                }
                else
                {
                    Debug.LogError("Object asset not found at path: " + assetToLoad);
                }
            }
            else if (selectedTerrainAsset != null)
            {
                //If the user imported a terrain data
                var assetToLoad = AssetDatabase.LoadAssetAtPath<TerrainData>(assetPath);
                if (assetToLoad != null)
                {
                    //Create a terrain object
                    GameObject newTerrainGameObject = Terrain.CreateTerrainGameObject(assetToLoad);
                    newTerrainGameObject.transform.position = new Vector3(0, 0, 0);
                    newTerrainGameObject.transform.rotation = new Quaternion();
                    CreateNavmesh(newTerrainGameObject);
                }
                else
                {
                    Debug.LogError("TerrainData asset not found at path: " + assetToLoad);
                }
            }
        }
        ...
    {
```

Next the spawned object/terrain needs to be processed. This part builds a navmesh on the object, and closes the editor window

```C#
    private void CreateNavmesh(GameObject _createdLevelObject)
    {
        if(_createdLevelObject.TryGetComponent(out NavMeshSurface navMesh))
        {
            navMesh.BuildNavMesh();
        }
        else
        {
            var newNavMesh = _createdLevelObject.AddComponent<NavMeshSurface>();
            newNavMesh.BuildNavMesh();
        }
        if (shouldCreateBootstrapSpawnpoint)
        {
            new GameObject("LevelBootstrapAssetSpawnPoint");
        }       
        this.Close();
    }
```


# Level Bootstrapper

## Variables
This tool is the simpler of the two. It stores references to every prefab you want to spawn. It also holds booleans for if it should spawn that item, and an int for how many of that item it should spawn. 

```C#
    [SerializeField] private GameObject core;
    [SerializeField] private GameObject portal;
    [SerializeField] private GameObject weaponPickup;
    [SerializeField] private GameObject healthPickup;
    [SerializeField] private GameObject meleeEnemy;
    [SerializeField] private GameObject rangedEnemy;
    [SerializeField] private GameObject patrolPath;

    private GameObject assetSpawnPoint;

    private int numberOfPortalsToSpawn;
    private int numberOfWeaponPickups;
    private int numberOfHealthPickups;
    private int numberOfStaticRangedEnemies;
    private int numberOfStaticMeleeEnemies;
    private int numberOfPatrolRangedEnemies;
    private int numberOfPatrolMeleeEnemies;

    private bool shouldSpawnCore;
    private bool shouldSpawnPortals;
    private bool shouldSpawnPickups;
    private bool shouldSpawnWeaponPickups;
    private bool shouldSpawnHealthPickups;
    private bool shouldSpawnEnemies;
    private bool shouldSpawnStaticEnemies;
    private bool shouldSpawnPatrolEnemies;
```

These fields are set in the inspector for the script.

<img width="425" height="273" alt="image" src="https://github.com/user-attachments/assets/15bff58f-e236-46be-8df0-cd3ea60fbcd9" />


## Offering The Player Choices
In a massive OnDraw method, we basically track if the player has elected to spawn types of items. if so we draw a field to ask how many of that object to spawn.

```C#
//This is an example snipit from the pickups spawn section
    private void DrawPickupUI()
    {
        shouldSpawnPickups = EditorGUILayout.Toggle("Spawn Pickups", shouldSpawnPickups);
        if (shouldSpawnPickups)
        {
            EditorGUI.indentLevel++;

            shouldSpawnWeaponPickups = EditorGUILayout.Toggle("Spawn Weapon Pickups", shouldSpawnWeaponPickups);
            if (shouldSpawnWeaponPickups)
            {
                EditorGUI.indentLevel++;
                numberOfWeaponPickups = EditorGUILayout.IntField("Number of Weapons:", numberOfWeaponPickups);
                EditorGUI.indentLevel--;
            }

            shouldSpawnHealthPickups = EditorGUILayout.Toggle("Spawn Health Pickups", shouldSpawnHealthPickups);
            if (shouldSpawnHealthPickups)
            {
                EditorGUI.indentLevel++;
                numberOfHealthPickups = EditorGUILayout.IntField("Number of Health Pickups:", numberOfHealthPickups);
                EditorGUI.indentLevel--;
            }
            
            EditorGUI.indentLevel--;
        }
    }
```

## Spawning selected choices
This operates similarly as above, iterating over every choice and spawning the desired quantity of each item.

```C#
        if(shouldSpawnPickups)
        {
            if(shouldSpawnWeaponPickups)
            {
                for (int i = 0; i < numberOfWeaponPickups; i++)
                {
                    var newWeaponPickup = Instantiate(weaponPickup, assetSpawnPoint.transform.position, assetSpawnPoint.transform.rotation);
                    newWeaponPickup.name = $"WeaponPickup{i}";
                }
            }
            if(shouldSpawnHealthPickups)
            {
                for (int i = 0; i < numberOfHealthPickups; i++)
                {
                    var newHealthPickup = Instantiate(healthPickup, assetSpawnPoint.transform.position, assetSpawnPoint.transform.rotation);
                    newHealthPickup.name = $"HealthPickup{i}";
                }
            }
        }
```

## Spawning Patrolling Enemies
Patrolling enemies are handled differently due to the fact that their path is a seperate prefab they must be associated with. It is handled by spawning the patrol point, and assigning it to the ranged enemy they are assigned to's AIController.

```C#
//When spawning enemies
            if(shouldSpawnPatrolEnemies)
            {
                for (int i = 0; i < numberOfPatrolRangedEnemies; i++)
                {
                    var newPatrollingRangedEnemy = Instantiate(rangedEnemy, assetSpawnPoint.transform.position, assetSpawnPoint.transform.rotation);
                    newPatrollingRangedEnemy.name = $"PatrollingRangedEnemy{i}";
                    CreatePatrolPathForEnemy(newPatrollingRangedEnemy);

                }
                for (int i = 0; i < numberOfPatrolMeleeEnemies; i++)
                {
                    var newPatrollingMeleeEnemy = Instantiate(meleeEnemy, assetSpawnPoint.transform.position, assetSpawnPoint.transform.rotation);
                    newPatrollingMeleeEnemy.name = $"PatrollingMeleeEnemy{i}";
                    CreatePatrolPathForEnemy(newPatrollingMeleeEnemy);
                }
            }
```

The created patrolling enemy game object is passed to the CreatePatrolPath method.

```C#
    private void CreatePatrolPathForEnemy(GameObject newPatrollingEnemy)
    {
        if (newPatrollingEnemy.TryGetComponent(out AIController aiController))
        {
            var newPatrolPath = Instantiate(patrolPath, assetSpawnPoint.transform.position, assetSpawnPoint.transform.rotation);
            if (newPatrolPath.TryGetComponent(out PatrolPath patrolPathComponent))
            {
                aiController.SetPatrolPath(patrolPathComponent);
                newPatrolPath.name = $"{newPatrollingEnemy.name}'s patrolPath";
            }
            else
            {
                DestroyImmediate(newPatrolPath);
            }
        }
    }
```
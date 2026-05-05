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

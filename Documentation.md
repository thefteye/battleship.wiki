In code base there are some of codes that don't have comments which are explaining the use of code. This list below is representing these codes after adding comments which are between double star quote.

*  In Player.vb files:

>     Private _Ships As New Dictionary(Of ShipName, Ship)() **'ships of player**
>     Private _playerGrid As New SeaGrid(_Ships) **'player grid**
>     Private _enemyGrid As ISeaGrid **'enemy grid**
>     Protected _game As BattleShipsGame **'battle ship game**

>     Private _shots As Integer **'shots that player made**
>     Private _hits As Integer **'hit that player has taken**
>     Private _misses As Integer **'misses that player make**

>     **''' <summary>**
>     **''' The number of hits the player has made**
>     **''' </summary>**
>     **''' <value>hits taken</value>**
>     **''' <returns>the number of hits taken</returns>**
>     Public ReadOnly Property Hits() As Integer
>         Get
>             Return _hits
>         End Get
>     End Property

>     **''' <summary>**
>     **''' IsDestroyed returns true if ship is destroyed**
>     **''' </summary>**
>     Public ReadOnly Property IsDestroyed() As Boolean
>         Get
>             'Check if all ships are destroyed... -1 for the none ship
>             Return _playerGrid.ShipsKilled = [Enum].GetValues(GetType(ShipName)).Length - 1
>         End Get
>     End Property

>     **''' <summary>**
>     **''' Add ship name so seagrid know to randomize deployment**
>     **''' </summary>  **
>     Public Sub New(ByVal controller As BattleShipsGame)
>         _game = controller

>         **'for each ship add the ships name so the seagrid knows about them**
>         For Each name As ShipName In [Enum].GetValues(GetType(ShipName))
>             If name <> ShipName.None Then
>                 _Ships.Add(name, New Ship(name))
>             End If
>         Next
>         RandomizeDeployment()
>     End Sub

>     **''' <summary>**
>     **''' Generate random ship deployment on the board**
>     **''' </summary>**
>     **''' <returns>the result of randomize ship deployment</returns>**            
>     Public Overridable Sub RandomizeDeployment()
>         Dim placementSuccessful As Boolean
>         Dim heading As Direction

>         **'for each ship to deploy in ship list**
>         For Each shipToPlace As ShipName In [Enum].GetValues(GetType(ShipName))
>             If shipToPlace = ShipName.None Then Continue For
>             placementSuccessful = False
>             'generate random position until the ship can be placed
>             Do
>                 Dim dir As Integer = _Random.Next(2)
>                 Dim x As Integer = _Random.Next(0, 11)
>                 Dim y As Integer = _Random.Next(0, 11)

* In Ship.vb file

>     Private _shipName As ShipName **'ship name**
>     Private _sizeOfShip As Integer **'size of ship**
>     Private _hitsTaken As Integer = 0 **'hit that ship has taken**
>     Private _tiles As List(Of Tile) **'tile to deploy a ship**
>     Private _row As Integer **'row of ship**
>     Private _col As Integer **'col of ship**
>     Private _direction As Direction **'direction of ship**

>     **''' <summary>**
>     **''' The column location of the ship**
>     **''' </summary>**
>     **''' <value>The topmost location of the ship</value>**
>     **''' <returns>the column of the ship</returns>**
>     Public ReadOnly Property Column() As Integer
>         Get
>             Return _col
>         End Get
>     End Property

>     **''' <summary>**
>     **''' The direction location of the ship**
>     **''' </summary>**
>     **''' <value>The topmost location of the ship</value>**
>     **''' <returns>the direction of the ship</returns>**
>     Public ReadOnly Property Direction() As Direction
>         Get
>             Return _direction
>         End Get
>     End Property

>     **''' <summary>**
>     **''' Add tile adds the ship tile**
>     **''' </summary>**
>     **''' <param name="ship">one of the ships</param>   ** 
>     Public Sub New(ByVal ship As ShipName)
>         _shipName = ship
>         _tiles = New List(Of Tile)()
>         'gets the ship size from the enumerator
>         _sizeOfShip = _shipName
>     End Sub

>     **''' <summary>**
>     **''' IsDestroyed returns if the ships is destroyed, if its destroyed it has number of size that ship has taken**
>     **''' </summary>**
>     Public ReadOnly Property IsDestroyed() As Boolean
>         Get
>             Return Hits = Size
>         End Get
>     End Property

>     **''' <summary>**
>     **''' Hit returns all hits that the ship taken when the ship is hit more than 1 time**
>     **''' </summary>**
>     Public Sub Hit()
>         _hitsTaken = _hitsTaken + 1
>     End Sub

* In SeaGrid.vb

>     Private Const _WIDTH As Integer = 10 **'width of sea grid**
>     Private Const _HEIGHT As Integer = 10 **'height of sea grid**

>     **'ship direction left and right**
>     If direction = direction.LeftRight Then
>        dRow = 0
>        dCol = 1
>     Else
>        dRow = 1
>        dCol = 0
>     End If

>      **'check ship if it fits the board**
>      If currentRow < 0 Or currentRow >= Width Or currentCol < 0 Or currentCol >= Height Then
>          Throw New InvalidOperationException("Ship can't fit on the board")
>      End If

* In GameLogic.vb
>     ''' <summary>
>     ''' **The GameLogic is responsible for creating the Battleship game screen
>     ''' aswell as playing the SwinGame intro music and cutscreen.**
>     ''' </summary>

* In GameResources.vb
>     ''' <summary>
>     ''' **The GameResources is responsible for loading game required resources.
>     ''' This includes all the sound files, music files, font types, background images, explosion images,
>     ''' deployment images (like Up, Down, Left, Right arrows for orientation) and ship images.
>     ''' aswell as playing the SwinGame intro music and cutscreen.**
>     ''' </summary>

* In UtilityFunctions.vb
>     ''' <summary>
>     ''' Plays sound and animation of explosion if user clicks on enemy boat.
>     ''' </summary>

>     ''' <summary>
>     ''' Plays sound and animation of explosion if user clicks on enemy boat.
>     ''' </summary>

* In Player.vb 
>     ... <summary>
>     ... public Player(BattleShipsGame controller): 
>         comment:- It is a constructor. Creates an instance of the class when the program is first run.
>     ... </summary>
>     ... <summary>
>     ... public virtual void RandomizeDeployment():
>     ... comment:- It checks if the ships have been placed by the user, If not it will run do loop which will randomize
>     ...           the placement of the ships.
>     ...</summary>
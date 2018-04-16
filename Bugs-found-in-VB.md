* AI is set to hard regardless of player preference

*Fix: Create AIEasyPlayer class and copy the basic functions over and edit the switch cases*

Lachlan
```
Select Case _aiSetting
            Case AIOption.Medium
                _ai = New AIMediumPlayer(_theGame)
            Case AIOption.Hard
                _ai = New AIHardPlayer(_theGame)
            Case Else
                _ai = New AIHardPlayer(_theGame)
        End Select
```
Liam
```
    Private Sub PerformSetupMenuAction(ByVal button As Integer)
        Select Case button
            Case SETUP_MENU_EASY_BUTTON
                SetDifficulty(AIOption.Hard)
            Case SETUP_MENU_MEDIUM_BUTTON
                SetDifficulty(AIOption.Hard)
            Case SETUP_MENU_HARD_BUTTON
                SetDifficulty(AIOption.Hard)
        End Select
        'Always end state - handles exit button as well
        EndCurrentState()
    End Sub
```

* When writing your name into scoreboard - only able to view 2 characters at once [HighScoreController.vb]

**NO LONGER AN ISSUE IN C#**

Lachlan
```
DrawBackground()
          DrawHighScores()
          SwinGame.DrawText("Name: ", Color.White, GameFont("Courier"), SCORES_LEFT, ENTRY_TOP)
          SwinGame.RefreshScreen()
```

* Ships get placed 4 spaces down from the mouse button [DeploymentController.vb]

*Fix: Currently unknown. Maybe remove ``` - FIELD_LEFT```?*

```
 Private Sub DoDeployClick()
        Dim mouse As Point2D

        mouse = SwinGame.MousePosition()

        'Calculate the row/col clicked
        Dim row, col As Integer
        row = Convert.ToInt32(Math.Floor((mouse.Y) / (CELL_HEIGHT + CELL_GAP)))
        col = Convert.ToInt32(Math.Floor((mouse.X - FIELD_LEFT) / (CELL_WIDTH + CELL_GAP)))

        If row >= 0 And row < HumanPlayer.PlayerGrid.Height Then
            If col >= 0 And col < HumanPlayer.PlayerGrid.Width Then
                'if in the area try to deploy
                Try
                    HumanPlayer.PlayerGrid.MoveShip(row, col, _selectedShip, _currentDirection)
                Catch ex As Exception
                    Audio.PlaySoundEffect(GameSound("Error"))
                    Message = ex.Message
                End Try
            End If
        End If
    End Sub
```
* Can't return to vertical ship placement mode after selecting horizontal. [DeploymentController.vb]

*Fix: Change one of the direction subtypes to UpDown*

```

If HumanPlayer.ReadyToDeploy And IsMouseInRectangle(PLAY_BUTTON_LEFT, TOP_BUTTONS_TOP, PLAY_BUTTON_WIDTH, TOP_BUTTONS_HEIGHT) Then
                EndDeployment()
ElseIf IsMouseInRectangle(UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP, DIR_BUTTONS_WIDTH, TOP_BUTTONS_HEIGHT) Then
                _currentDirection = Direction.LeftRight
ElseIf IsMouseInRectangle(LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP, DIR_BUTTONS_WIDTH, TOP_BUTTONS_HEIGHT) Then
                _currentDirection = Direction.LeftRight
ElseIf IsMouseInRectangle(RANDOM_BUTTON_LEFT, TOP_BUTTONS_TOP, RANDOM_BUTTON_WIDTH, TOP_BUTTONS_HEIGHT) Then
                HumanPlayer.RandomizeDeployment()
End If
```

* When clicking the play button, the program attempts to place a ship below the play button. (Liam)

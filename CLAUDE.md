# Summoner Scanner - Claude Development Guide

## Project Overview

Summoner Scanner is a Windows Forms application written in C# that helps League of Legends players track and analyze summoner performance across matches. The application fetches match history data from the Riot Games API and allows users to maintain lists of high-impact and low-impact players with notes.

**Important**: This project isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties.

## Technology Stack

- **Framework**: .NET Framework 4.7.2
- **UI**: Windows Forms
- **Language**: C#
- **API Client**: Camille (Riot Games API wrapper)
- **Target Platform**: Windows Desktop (WinExe)
- **Data Persistence**: Plain text files

## Project Structure

```
Summoner-Scanner/
├── MainForm.cs              # Main application window with player lookup and list management
├── MainForm.Designer.cs     # Auto-generated UI designer code for MainForm
├── MainForm.resx            # Resources for MainForm
├── DetailsForm.cs           # Details view for individual players
├── DetailsForm.Designer.cs  # Auto-generated UI designer code for DetailsForm
├── DetailsForm.resx         # Resources for DetailsForm
├── Program.cs               # Application entry point
├── Properties/              # Assembly info, resources, and settings
├── InstructionsList.txt     # User instructions content
├── Lists/                   # Directory for saved player lists (created at runtime)
│   ├── Strong_list.txt      # High impact players list
│   ├── Weak_list.txt        # Low impact players list
│   └── Player.txt           # Last searched player name
├── SummonerNotes.csproj     # MSBuild project file
└── SummonerNotes.sln        # Visual Studio solution file
```

## Key Components

### MainForm.cs
The primary form containing all core functionality:

**Core Variables:**
- `InstructionsList[]`: Loaded instructions for users
- `StrongList`: List of high-impact players with notes
- `WeakList`: List of low-impact players with notes
- `playerTeam`: The team ID (100 or 200) of the searched player

**Key Methods:**
- `GetPlayers()`: Fetches match history from Riot API (lines 275-331)
- `LoadWeakAndStrong()`: Loads saved player lists from files (line 266-272)
- `SaveWeakAndStrong()`: Persists player lists to files (line 233-238)
- `ShowDetailsForm()`: Opens details dialog for selected player (line 171-174)
- `AddToList()`: Adds selected players to Strong/Weak lists with notes (line 46-66)
- `GetData()`: Processes participant data from match results (line 339-345)

**Event Handlers:**
- Selection change handlers that clear other listbox selections
- Button click handlers for Add, Remove, Clear, Details, Lookup
- Text input handlers for placeholder text behavior

### DetailsForm.cs
Displays detailed information about a selected player including their notes parsed into separate lines.

### InputBox Helper Class
Custom dialog implementation for collecting user input (notes for players).

### ParticipantData Class
Data structure for player match performance:
- `ChampionPlayed`: Champion name
- `TeamPosition`: Role (TOP, JUNGLE, MID, BOT, SUPPORT, or "ARAM")
- `Kills`, `Deaths`, `Assists`: KDA stats

## Configuration

### Riot API Key
The application requires a Riot Games API key stored in the Web.config file:
```xml
<appSettings>
  <add key="RiotApiKey" value="YOUR_API_KEY_HERE" />
</appSettings>
```

**Note**: The API key is read via `WebConfigurationManager.AppSettings["RiotApiKey"]` in `MainForm.cs:276`

### Hard-Coded Paths
**WARNING**: There is a hard-coded path that should be fixed:
- `MainForm.cs:181` - InstructionsList.txt path: `"C:\\Users\\bradc\\DevDrives\\SummonerNotes\\InstructionsList.txt"`
  - This should use a relative path or `Application.StartupPath`

## Data Persistence

The application saves data to plain text files in the `./Lists/` directory:
- **Strong_list.txt**: High-impact players (format: `PlayerName: notes`)
- **Weak_list.txt**: Low-impact players (format: `PlayerName: notes`)
- **Player.txt**: Last searched summoner name (for auto-population on restart)

Files are loaded on startup and saved on form closing.

## Development Patterns

### Naming Conventions
- Public methods use PascalCase
- Local variables use camelCase
- Controls follow descriptive naming: `StrongBox`, `WeakBox`, `AlliedBox`, `EnemyBox`

### Code Style
- Uses new-line brace style for C#
- Method definitions have opening brace on new line
- Control flow statements (if/else/foreach) have opening brace on same line
- Extensive use of event handlers and Windows Forms patterns

### Current Code Quality Issues
The README.md lists several needed refactorings:
- Methods should be more single-purpose
- Need to create classes for consistent object structures
- Better separation of concerns needed

## Known Issues & TODOs

From README.md, current development priorities:

**Code Cleanup:**
- Refactor methods to be more single-purpose
- Create classes for consistent object structures

**Missing Features:**
- Champion icons for player names
- Background colors for win/loss indicators
- Case-insensitive user input handling
- Settings dialog (summoner name caching, region selection, window resize, customizable stats display)
- Game quality measurement metrics

**Planned Features:**
- Overwolf Electron redesign with match detection
- Enhanced player tracking with match history and stats
- In-game overlay for player information

## Working with the Riot Games API

### API Structure
The application uses the Camille library to interact with Riot's API:

**Key API Endpoints Used:**
1. **Summoner V4**: Get summoner by name (`GetBySummonerName`)
2. **Match V5**: Get match IDs by PUUID (`GetMatchIdsByPUUID`)
3. **Match V5**: Get match details (`GetMatch`)

**Regional Routing:**
- Platform: `PlatformRoute.NA1` (for summoner lookups)
- Regional: `RegionalRoute.AMERICAS` (for match data)

### API Response Processing
Match data processing flow (MainForm.cs:300-330):
1. Fetch match IDs for summoner's PUUID
2. Retrieve full match details for each match ID
3. Extract participant data for all 10 players
4. Determine player's team (100 or 200)
5. Separate allied and enemy players
6. Calculate and format KDA statistics
7. Display in respective listboxes

## Testing Considerations

Currently, there are no automated tests. When adding tests, consider:
- Mock the Riot API client (Camille) to avoid API rate limits
- Test file I/O operations with temporary directories
- Test list management operations (add/remove/clear)
- Validate KDA calculation logic (note: division by zero handled with ternary)
- Test player parsing logic (extracting names from formatted strings)

## Building & Running

### Prerequisites
- Visual Studio 2015 or later (uses ToolsVersion 15.0)
- .NET Framework 4.7.2
- Valid Riot Games API key

### Build Steps
1. Restore NuGet packages (should auto-restore)
2. Update `App.config` with your Riot API key
3. Fix hard-coded file path in `MainForm.cs:181`
4. Build solution (F6 in Visual Studio)
5. Run (F5 in Visual Studio)

### Dependencies
All dependencies are managed via NuGet:
- Camille (Riot API client)
- Camille.Core, Camille.Enums, Camille.RiotGames
- Newtonsoft.Json
- Various Microsoft.Extensions packages
- System.Text.Json

## Git Workflow

**Current Branch**: `claude/create-claude-md-01XpxDYygSU1CtiSCNcCmc1n`

When making commits:
- Use descriptive commit messages
- Follow the existing commit style (see recent commits)
- Group related changes together
- Don't commit sensitive data (API keys, credentials)

## Tips for Claude Code

### When Adding Features
1. **Read first**: Always read the relevant files before modifying
2. **Preserve patterns**: Match existing code style and patterns
3. **Windows Forms**: Remember this is Windows Forms, not WPF - event handlers are in code-behind
4. **API limits**: Be mindful of Riot API rate limits when testing
5. **File paths**: Convert any hard-coded paths to relative or use `Application.StartupPath`

### Common Tasks

**Adding a new player list feature:**
1. Update the relevant ListBox control in MainForm.Designer.cs
2. Add event handlers in MainForm.cs
3. Update save/load methods to include new list
4. Create corresponding text file in Lists/ directory

**Modifying API calls:**
1. Check Camille library documentation
2. Ensure proper regional routing (NA1 vs AMERICAS)
3. Handle potential null values in API responses
4. Consider rate limiting

**UI Changes:**
1. Modify Designer.cs files or use Visual Studio Designer
2. Update event handler subscriptions if needed
3. Test with various window sizes

### Important File Locations

- **Riot API Key**: Should be in `App.config` (not tracked in git)
- **User Lists**: `./Lists/` directory (created at runtime)
- **Instructions**: `InstructionsList.txt` (needs path fix)
- **Main Logic**: `MainForm.cs` lines 275-361 for API interaction

## Security Notes

- Never commit API keys to version control
- The `.gitignore` should exclude `App.config` or use config transforms
- Player notes are stored in plain text - consider encryption for sensitive data
- API key is read from config at runtime (MainForm.cs:276)

## Performance Considerations

- API calls are synchronous (blocking UI) - consider async/await for better UX
- Match history is fetched all at once - could implement pagination
- No caching of API responses - repeated lookups fetch fresh data each time
- File I/O is synchronous - acceptable for small list files

## Future Architecture Recommendations

From the planned features, consider:
- Migrate to Electron/Overwolf for better integration
- Implement proper data models (classes) instead of string parsing
- Add a data access layer for file operations
- Consider using SQLite for structured data storage
- Implement async/await pattern for API calls
- Add dependency injection for better testability

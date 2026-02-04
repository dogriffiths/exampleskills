# ExampleSkills

This repository contains a set of example **skill** files that can be used with Claude.ai and ChatGPT.

Claude currently supports installing skills so they are available in any chat. ChatGPT currently requires you to upload a skill file into each chat before using it.

## Skills

### Tasks to MS Project XML Converter

#### Description

This skill converts task tables with dependencies into Microsoft Project XML format that can be imported into MS Project, Merlin, and other compatible project management tools.

#### What It Does

Transforms tabular task data (typically from spreadsheets or databases) into properly formatted MS Project XML files, preserving:
- Task names and unique identifiers
- Duration estimates in flexible formats (hours, days, weeks)
- Task dependencies with full MS Project relationship types (Finish-to-Start, Start-to-Start, Finish-to-Finish, Start-to-Finish)
- Multiple dependencies per task
- Proper task hierarchy and scheduling constraints

#### Required CSV Columns

Your input CSV should have these columns (column names are flexible):

- **Task Name**: `name`, `Name`, or `Task`
- **Task ID**: `id` or `ID` (numeric identifier)
- **Duration**: `duration`, `Duration`, or `Estimate` (e.g., "8h", "2d", "1w")
- **Dependencies**: `dependencies`, `Dependencies`, or `Predecessors` (e.g., "1FS", "2SS", or "3FS,4FS")

**Important**: When a task has multiple dependencies, quote the field: `"3FS,4FS"`

#### When to Use This Skill

Use this skill when you need to:
- Convert a task list from a spreadsheet or table into MS Project format
- Export project planning data to MS Project without manual entry
- Create MS Project files programmatically from task databases
- Generate project schedules that can be opened in MS Project, Merlin, or other compatible tools
- Migrate task data from other systems into MS Project

#### Key Features

✅ **Flexible Input**: Accepts CSV files with task data  
✅ **Flexible Column Names**: Recognizes common variations of column names  
✅ **Smart Duration Parsing**: Understands "8h", "2d", "1w", "40 hours", etc.  
✅ **Full Dependency Support**: All MS Project dependency types (FS, SS, FF, SF)  
✅ **Multiple Dependencies**: Handles complex task relationships  
✅ **MS Project Compatible**: Generates standard XML that imports cleanly  
✅ **Tested with Merlin**: Verified compatibility with popular MS Project alternatives

#### Example CSV Format

```csv
id,name,duration,dependencies
1,Design Phase,16h,
2,Development,40h,1FS
3,Testing,24h,2FS
4,Deployment,8h,"2FS,3FS"
```

#### Output

Generates `.xml` files that can be directly imported into Microsoft Project, Merlin Project, or any other tool that supports the MS Project XML format.
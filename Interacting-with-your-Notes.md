## Append-OMDVaultNoteContent  
This function appends content to an existing note in your Obsidian vault.  
  
### Parameters  
`-Name` : A string containing the name of the note to which you'd like to append content.  
`-RelativePath` : A string containing the relative path to the directory in your vault containing the note to which you'd like to append content.  
`-FullPath` : A string containing the full path to the directory containing the note to which you'd like to append content.  
`-Content` : A string containing the content you'd like to append to the end of the specified note.  
  
### Examples  
Append 'This is some content to append to the end of the note.' to the 'How to create a new note' note in the top-level directory of your Obsidian vault.  
```PowerShell
Append-OMDVaultNote -Name 'How to create a new note' -Content 'This is some content to append to the end of the note.'
```
  
Append 'This is some content to append to the end of the note. to the 'How to create a new note' note in the specified relative path.  
```PowerShell
Append-OMDVaultNote -Name 'How to create a new note' -Content 'This is some content to append to the end of the note.' -RelativePath 'daily_notes\september'
```
  
Append 'This is some content to append to the end of the note. to the 'How to create a new note' note at the specified path.  
```PowerShell
Append-OMDVaultNote -Name 'How to create a new note' -Content 'This is some content to append to the end of the note.' -FullPath 'C:\Users\john.smith\Documents\Obsidian\daily_notes\september'
```
  
## Get-OMDVaultNoteContent  
This function gets the content of the specified note from your Obsidian vault.  
  
### Parameters  
`-Name` : A string containing the name of the note of which you'd like to get the content.  
`-RelativePath` : A string containing the relative path to the directory in your vault containing the note of which you'd like to get the content.  
`-FullPath` : A string containing the full path to the directory containing the note of which you'd like to get the content.  
  
### Examples  
Get the content of the note called 'How to create a new note' in the 'daily_notes\september' directory of your Obsidian vault.  
```PowerShell
Get-OMDVaultNoteContent -Name 'How to create a new note' -RelativePath 'daily_notes\september'
```
  
Get the content of the 'How to create a new note' note from the 'C:\Users\john.smith\Documents\Obsidian\daily_notes\september' directory.
```PowerShell
Get-OMDVaultNoteContent -Name 'How to create a new note' -FullPath 'C:\Users\john.smith\Documents\Obsidian\daily_notes\september'
```
  
Get the content of the 'How to create a new note' note from the top-level directory of your Obsidian vault.  
```PowerShell
Get-OMDVaultNoteContent -Name 'How to create a new note'
```
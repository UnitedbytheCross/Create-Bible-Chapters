# Create-Bible-Chapters
A PowerShell script to simplify the process of creating empty .txt files for each chapter of each book of the Bible.

## How to run it:
1. Open PowerShell

2. Navigate to where you saved it:
cd C:\path\to\where\you\saved\it

3. Run it:
`.\CreateBibleChapters.ps1`


### Note:
If PowerShell blocks it (execution policy), run this first:
<br>
`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`

Then run the script again.

Since you used -Scope Process, the change only applies to that PowerShell session. Once you close the terminal window, the policy reverts to the default automatically.

It still allowed the script to be run after however, so if you want to confirm or explicitly revert anytime, run:

`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Default`

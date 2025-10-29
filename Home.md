Welcome to the jubilant-parakeet wiki!


Get-ChildItem -Path C:\ -Filter firefox.exe -Recurse -ErrorAction SilentlyContinue -Force | Select-Object -ExpandProperty FullName | Out-File "C:\temp\firefox search.txt"
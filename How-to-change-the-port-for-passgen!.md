By default, the passgen runs on PORT ```3000```. Being a developer this may be a conflicting issue with other ports. So there's a way to change the port this service runs on! You can do this by following the steps below

1. Open Main.js
2. Go to line 14, you should see ```const port = 3000```
3. Change 3000 to whatever number you'd like!
4. Go to line 27, ```opn('http://localhost:3000')``` and replace 3000 with the port above
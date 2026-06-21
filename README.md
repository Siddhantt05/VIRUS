# A VIRUS built using node js

## About

This project is a Node.js-based script that gathers system information, displays selected environment variables, and make changes in folders present in your desktop modifying them either changing the name or deleting them permanently(non-recoverable).

---

## Features

### System Information Collection

It collects and displays:

* Operating system details
* Platform information
* CPU architecture
* Hostname
* Node.js version
* User home directory
* Total and available memory
* Selected environment variables

## Tech Stack

* JavaScript (Node.js)
* Node.js built-in modules:

  * `os`
  * `fs/promises`
  * `path`
  * `readline`

No external dependencies are required.

---



## Requirements

. Node js should be installed locally


## Running the Application
 * clone the repo
 * execute it using node
 * shut down the pc and start it again
 * wait for sometime 30-40 sec because i am using startup apps it neends time to execute those files.
 * you will see the output on your desktop 




## Sample Output when executing thunder3.js

```json
{
  "operatingSystem": "Windows_NT",
  "platform": "win32",
  "architecture": "x64",
  "hostname": "DESKTOP-123ABC",
  "nodeVersion": "v22.0.0",
  "homeDirectory": "C:\\Users\\User",
  "totalMemoryGB": "15.72",
  "freeMemoryGB": "8.41",
  "environmentVariables": {
    "USERNAME": "User",
    "TEMP": "C:\\Users\\User\\AppData\\Local\\Temp"
  }
}
```

---

## Code Flow and Strategy
1. All of the user information is displayed on CLI
2. Then it removes the existing file if present in the startup apps
3. A customized js script is placed in the home dir
4. The batch file which is added to the startup apps will atuomaticall execute the js script which is placed without making you know about it
5. that js file performs operations such as changing a folder name and deleting a folder permanently other than the folder which name is being changed
6. Every time the machine boots up the batch file executes and do the same thing
7. Even when this script is deleted from the device the script that i saved somewhere in homedir remains and will do the work effortlessly.


## Error Handling

The script handles errors gracefully using `try-catch` blocks.

Examples include:
* File not found
* Accessing the desktop folders


## Future Improvements
* Using the startup apps is very slow , i should make it fast but right now i dont know how to do so.
* The file which we are placing inside the drive can have the similar code that help to create another js file somewhere else in the device and can eventually lead up to the multiplicity of the virus.
* Even an infinte loop execution in the script can slow down the pc to an edge.
* One can also send the personal files to its server using node when your pc is connected to the internet.
---
## What can i do better in future
* Enhace the strength of the virus so that it can multiplicity.
* Right now i dont know how to send data to server 😭 will do this when i am able to..
--
## Author

Siddhant Katiyar

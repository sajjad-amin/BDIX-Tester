# BDIX Tester

A desktop application for searching BDIX servers — the shared servers reachable through Bangladesh's Internet Exchange (BDIX) via participating ISPs. It helps you check which BDIX servers are reachable from your connection.

## Files in this repository

| File | Description |
| --- | --- |
| `bdix_tester_setup.exe` | Windows installer |
| `BDIX.jar` | Java version (requires a Java runtime) |
| `bdix_server_list.txt` | The list of BDIX servers the app checks |

## Usage

### Windows

Download and run `bdix_tester_setup.exe`, then launch BDIX Tester from the Start menu.

### Java (any platform with Java installed)

```sh
java -jar BDIX.jar
```

Then run a search in the app to see which servers from `bdix_server_list.txt` respond on your connection. Results depend on your ISP — a server that is unreachable for you may work on another ISP's BDIX connection.

## Contributing

Found a BDIX server that is missing from `bdix_server_list.txt`, or one that no longer responds? Please open an issue with the server address and your ISP so the list can be kept up to date.

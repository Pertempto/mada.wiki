## Components
### Mobile App
* Users interact with the system through a simple mobile app, written in [Flutter](https://flutter.dev).
* At first, the app will only allow very simple requests.
  * Example requests:
    * "List all items that are directly related to this item."
    * "List all items that match this relation."
* Later, the app will allow the users to build more complicated queries to send in their requests.

### Backend
* The Backend runs on a designated computer.
  * This can be an older PC that is no longer used.
  * It needs to be powered on and connected to the Internet at all times.
  * Otherwise, the users' requests won't get responses.
* It processes and stores all the data on an external storage device, most likely a high capacity flash drive.
  * The data is stored primarily in an Sqlite3 database file.
  * Other data that is too large to fit in the database is stored in other files on the storage device.
    * The datafile uses the filenames of these files to point to them.

## Dependencies
* [eye_are_cue](https://github.com/Pertempto/eye_are_cue) - `mada` uses the `eye_are_cue` library to facilitate communication between the Mobile App and the Backend.
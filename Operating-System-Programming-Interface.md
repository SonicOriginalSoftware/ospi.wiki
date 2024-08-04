# Specification

## Entities

These are objects which can be operated on

- Pipe
- Char
- Directory
- Block
- File
- Link
- Socket
- Variable

## Operators

These are operations the operating system can perform

- Create
- Read
- Update
- Delete
- Execute
  - Applies only to
    - File
    - Directory
    - Link
    - Socket

Each operator in turn has owners (user, group, and other) and respective permissions for each owner. e.g.:

`/home/user/file`

|  User   |  Group  | Other  |
| ------  | ------- | ------ |
| `user`  | `staff` |        |

|  User   |  Group  | Other  |
| ------  | ------- | ------ |
| Read    | Read    | Read   |
| Create  | Create  |        |
| Update  | Update  |        |
| Delete  | Delete  |        |
| Execute |         |        |

`/opt/directory`

|  User   |  Group  | Other  |
| ------  | ------- | ------ |
| `root`  | `admin` |        |

|  User   |  Group  | Other  |
| ------  | ------- | ------ |
| Read    | Read    | Read   |
| Create  |         |        |
| Update  |         |        |
| Delete  |         |        |
| Execute |         |        |

Effectively, `Create`, `Update`, `Delete` combine into the conventional `write` file system permission.

# Examples

## Create File

## Update Ownership

## Update Mode

## Delete Directory



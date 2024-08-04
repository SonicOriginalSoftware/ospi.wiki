Tools and operations outside of those enumerated here are beyond the scope
and core responsibility of an operating system platform.

# Entities

These are objects which can be operated on

- Pipe
- Char
- Directory
- Block
- File
- Link
- Socket
- Variable

# Operators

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

Conventional `write` permissions imply permission to perform `Create`,
`Update`, and `Delete` Operations.

Each operator in turn has permission categories (user, group, and other)
and respective permissions for each owner. e.g.:

> `/home/user/file`

|  User   |  Group  | Other  |
| ------  | ------- | ------ |
| `user`  | `staff` |        |

|  User   |  Group  | Other  |
| ------  | ------- | ------ |
|  Read   |  Read   |  Read  |
| Create  |         |        |
| Update  |         |        |
| Delete  | Delete  |        |
| Execute |         |        |

> `/etc/app-directory/`

|  User   |  Group  | Other  |
| ------  | ------- | ------ |
|  `app`  | `admin` |        |

|  User   |  Group  | Other  |
| ------  | ------- | ------ |
|  Read   |  Read   |        |
| Create  |         |        |
| Update  |         |        |
| Delete  |         |        |
| Execute |         |        |

# Examples

## Create File

- Requires `write` permissions

## Update Ownership

- Requires `write` permissions

## Update Mode

- Requires `write` permissions

## Delete Directory

- Requires `write` permissions

## Execute File

- Requires `write` permissions

## Read Directory

- Requires `read` permissions

## Read File

- Requires `read` permissions

## Read File Contents

- Requires `read` permissions

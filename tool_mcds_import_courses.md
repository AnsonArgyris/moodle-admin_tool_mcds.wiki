## Request
Requests courses from a moodle instance and restores them
```
tool_mcds_import_courses
```

## Example Usage
```
{{moodle-api}}/webservice/rest/server.php?wstoken={{user-token}}&{{format}}&wsfunction=tool_mcds_import_courses&courseids[0]=1&courseids[1]=2
```

## Parameters
### Header Paramerters
no

### Url Paramerters
_[optional] key -> {type} value_
* `moduleid` -> `{array}` Mandatory course ids to be restored

## Example Response
_[optional] key -> {type} value_
* ` id` - `{int}` id of course
* ` checksum` - `{string}` check sum of course backup data
* ` backupfile` - `{url}` url to the backup file
``` 
{
    "courses": [
        {
            "id": 123,
            "checksum": "120EA8A25E5D487BF68B5F7096440019",
            "backupfile": "https://abc.com"
        },
        {
            "id": 456,
            "checksum": "120EA8A25E5D487BF68B5F7096440019",
            "backupfile": "https://abc.com"
        }
    ]
}
``` 

## Versions
* ...
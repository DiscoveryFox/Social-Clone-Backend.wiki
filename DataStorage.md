# config.py

```python
class Config:
    def __init__(self, config_path: str):
        """
        Loads the json config from the supplied file.

        :param config_path: str: The path to the json file you want to load.
        :return: None
        """
        pass
```
The file you want to select must be in a valid `json` format. The file must include atleast these fields:
```json
{
  "user": "<your username>",
  "password": "<your password>",
  "host": "<your host>",
  "database": "<your database name>",
  "pool_name": "<name of your database pool>",
  "pool_size": <size of connectionpool>
}
```

# storage.py
```python
class Database:
    def __init__(self, db_config: dict | str) -> None:
        """
        Establishes the connection to the MySQL database.
        """
        pass
```


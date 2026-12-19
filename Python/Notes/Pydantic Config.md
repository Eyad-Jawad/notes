We can use `pydantic-settings` for app configuration, for it is convenient:

```Python

from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
	model_config = SettingsConfigDict(
		env_file=".env", # The env file from which we import stuff
		env_file_encoding="utf-8",
	)
	
	secret_key: SecretStr
	algorithm: str = "HS256"
	access_token_expire_minutes = 30
	
settings = Settings()

```

the `secret_key` censors `env` file stuff In case you print or log things by mistake. It maps to `SECRET_KEY` in the `.env` file, so does the other attributes. This is a good way to generate a secret key: 

```Bash

python -c "import secrets; print(secrets.token_hex(SIZE))"

```


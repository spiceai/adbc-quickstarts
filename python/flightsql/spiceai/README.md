<!--
Copyright 2026 Columnar Technologies Inc.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Connecting Python and Spice.ai with ADBC

## Instructions

This example uses [Spice.ai](https://spice.ai/), an AI-native data and SQL platform that supports Arrow Flight SQL.

### Prerequisites

1. [Install uv](https://docs.astral.sh/uv/getting-started/installation/)

1. [Install dbc](https://docs.columnar.tech/dbc/getting_started/installation/)

### Set up Spice.ai

1. Create a Spice.ai account and app in [Spice Cloud](https://spice.ai/).

2. Create an API key for your app.

### Connect to Spice.ai

1. Install the Flight SQL ADBC driver:

    ```sh
    dbc install flightsql
    ```

2. Customize the Python script `main.py` as needed.
    - Change the connection arguments in `db_kwargs`.
        - `uri` is the Flight SQL endpoint for Spice.ai. The default endpoint in this example is `grpc+tls://flight.spiceai.io`.
        - `adbc.flight.sql.authorization_header` is the authorization header used for requests. Replace `YOUR_AUTH_TOKEN` with your Spice.ai API key.
    - Customize the SQL SELECT statement in `cursor.execute()` for your app.

3. Run the Python script:

    ```sh
    uv run main.py
    ```

### Clean up

No additional cleanup is required.

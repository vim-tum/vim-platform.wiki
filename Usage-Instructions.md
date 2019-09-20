### Register & Login as a User
- In the landing page, register yourself as a user by providing a username and password. Use this information to login to the system afterwards. Make sure ElasticSearch is running on the host and port given in `vim-platform/Backend/oeda/databases/user_db_config.json`

### Create a Target System
- Navigate to `Target Systems` section and press `Create Target System` button
- You can customize your target system or select among available definitions from the pop-up. Make sure to fill-in the required fields and adhere to the naming conventions if you will use one of the available target system definitions

### Create an Experiment
- Navigate to `Experiments` section and press `Create Experiment` button.
- Select a target system among available ones
- Provide a name for the experiment
- Select the data type to be considered
- Add at least one `Input Parameter` to the experiment
- Provide required parameters for `Input Parameter(s)`
- Provide required parameters for other fields of the experiment
- Press `Create Experiment` button on top-right
- Upon successful creation of experiment, you will be redirected to the `Experiments` page

### Examining the Results of a Running Experiment
- After creating the experiment, navigate to `Experiments` section
- Press `Results` button to examine the newly-created experiment. Please wait for the target system to be active and start providing the data. Plots will be updated in real-time

### Examining the Results of a Successful Experiment
- After the experiment has ended successfully, you will be redirected to `Successful Experiment Results` page
- In this page you can also see the results of statistical tests and some additional plots
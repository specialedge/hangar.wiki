Hangar is built from some core components...

### Basic Components

**API **: Where we convert the requests from the various package management tools into native requests within Hangar. This app should be stateless as we will - in most cases - be running more than one instance.

**Storage **: This is where we store the artefacts that we intend to manage. This storage will vary depending on the set-up of the squad, team, group, org running it so we want to make sure the storage layer is abstracted away. 

**Index **: This is a quick-access way of finding where particular packages exist in order to route requests without having to access the storage (as it may be slow access). The index should be able to be re-built from the storage(s), we should not have to save the state of the index. That being said, we may save a version of it in order to speed up recovering from a disaster recovery scenario. 

### Advanced Components

**Master **: In more complicated deployment models, we will have a lightweight master service to allow a general healthcheck of the system as well as management of regional deployments and replication. 

**User Interface** : The UI will not be embedded into the Core Components but will sit separately and utilise APIs to gather information on the platform. 

**Lifecycle Service** : This service will contain stateful details about what artefacts are being used, where, by whom and will potentially be responsible for removing them from Hangar. This microservice will sit independently of the core components. 
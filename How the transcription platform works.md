This page gives a general overview of how transcription projects are created, configured, and managed on the platform. It ties together the more detailed guides found throughout the wiki and explains how everything fits together.

<br>

#### Starting a new project

All new projects begin with a person requesting to have a project added to the platform to support their digitisation efforts. This person becomes the **project owner** and is responsible for preparing the project data. 

See the guide: [Preparing data for transcription projects](https://github.com/NHMDenmark/DaSSCo-Transcription/wiki/Preparing-data-for-transcription-projects)

Once the project data is ready, it is sent to the **platform administrator**, who then adds the project to the platform. 

See the guide: [How to add a new transcription project](https://github.com/NHMDenmark/DaSSCo-Transcription/wiki/How-to-add-a-new-transcription-project)

<br>

#### Projects and Fields

Each project is assigned one or more **fields** that make up the transcription form for that project. The fields represent the individual data elements to be transcribed from specimen labels (e.g., collector, date, locality).

Projects and fields are managed separately. This means:

- Fields can be reused across multiple projects
- Fields should **not be edited** once they are in use, especially if they were designed for a specific project
- New fields can be created as needed for custom project requirements

The platform supports a wide range of field types and is highly flexible in how fields are configured. 

See the [list of field types](https://github.com/NHMDenmark/DaSSCo-Transcription/wiki/Field-types-available-on-the-platform) and refer to the **type-specific guides** in the sidebar for specific instructions.

<br>

#### Adding Users

If the project owner wants specific individuals to participate in the project, they can request for new users to be added to the platform. 

See the guide: [How to add a new user](https://github.com/NHMDenmark/DaSSCo-Transcription/wiki/How-to-add-a-new-user), which includes information about the different user categories.

<br>

#### Languages and platform texts

The platform supports multiple languages. 

To add a new language, follow the guide: [How to add a new language](https://github.com/NHMDenmark/DaSSCo-Transcription/wiki/How-to-add-a-new-language). 

When a language is added, all platform interface texts for that language must be added manually. 

See the guide: [How to add and edit platform texts]().

<br>

#### Submissions and Validation

Users transcribe data by filling out forms defined by a project's fields. All users can access a list of their own submissions. Administrators have access to all submissions across the platform.

Transcribed values are automatically validated using a point-based system:

- Each value earns points when it matches submissions from other users
- Once a value reaches **60 points**, it is considered **validated**
- Points are awarded **per field** within each submission

Users gain experience levels based on the number of their validated submissions. As they contribute more validated transcriptions, they are automatically promoted to higher levels. Higher-level users contribute more points per field, meaning their submissions have a greater impact on validation. This reflects their growing experience on the platform and helps ensure that data is validated more efficiently and reliably.

<br>

#### Exporting validated values

Administrators can export the validated values from the platform in either CSV or JSON format. 

Go to this page for more information: [How to export validated values](https://github.com/NHMDenmark/DaSSCo-Transcription/wiki/How-to-export-validated-values)


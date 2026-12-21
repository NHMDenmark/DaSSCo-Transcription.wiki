
If you want to use the transcription platform for one of your digitisation projects, please see the protocol below for how to prepare data for a project.

If you have any questions, please contact transcription@dassco.dk.
<br>
<br>
### Protocol for preparing project data: 

<br>

#### Prepare images

Images of specimens/specimen labels should be of high enough quality so that the text on the labels is readable.

Images might need to be downsampled. If they are too big, the load speed on the platform becomes slow.

Images should be accessible through an URL. This is currently achieved by importing them to the Specify Web Asset Server. If the images for the project are not already available through the Specify Web Asset Server, contact the Specify team for assistance at specify@snm.ku.dk.

<br>

#### Prepare project file with imageURLs

You need to prepare a project file for the platform with the imageURLs for all the specimen images. Follow the guide below:

1.	Create a spreadsheet with two columns with the following column headers; "specimen_id" and "images".

	![](https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/example_project_file_empty.png?raw=true)
	
	<br>
	
1.	Do a query in Specify with Collection Object as base table:<br> 
 	a.	Query for Catalog Number and CollectionObjectAttachments - Attachment - (formatted).<br> 
	b.	Click “Choose formatter” and choose "Attachment_mediaURL".<br>
	c.	Add whatever other fields to the query that you need in order to only get the specific records that are relevant for your project.<br>
	d.	Execute the query and export the result.

	![](https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/example_Specify_query.png?raw=true)

	![](https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/example_query_result.png?raw=true)
	
	<br>

1.	Copy-paste the catalog numbers and the imageURLs from the Specify query export file to the spreadsheet with the two columns. Catalog numbers should be copied to the "specimen_id" column and the imageURLs should be copied to the "images" column.

	![](https://github.com/NHMDenmark/DaSSCo-Transcription/blob/main/Wiki_images/example_project_file.png?raw=true)
	
	<br>

1.	The platform only accepts project files as csv files so save the spreadsheet as a csv.

<br>

#### Prepare Picklists
For certain fields it is wise to prepare a picklist, as you set up your project. Examples of this could be a list of localities, determiners or collectors. Some of these might be fully or partially obtained from Specify using a query. A picklist ensures that users will submit similar values, increasing validation and decreasing duplicate values in Specify, e.g. the same collector validated as L. Vilhelmsen and Lars Vilhelmsen. For Locality a picklist is essential, as the field contains exploded values, e.g. One locality will point to a specific value for the locality name, faunal district and latitude and longitude etc. Without a picklist, these values will have to be manually typed, but this is not possible, as it is often not information that can be deduced from the label. Therefore, without a picklist, we can only transcribe verbatim locality.
<br>

#### Prepare project fields

You need to choose what type of data you want transcribed from the images, i.e. which fields should be assigned to the project. Examples of fields are:

1.	Verbatim locality
2.	Locality
3.	Date collected
4.	Collector
5.	Determiner

The fields in the platform are very customisable, and thus it will be easy to add or edit fields to suit the needs of your specific project, e.g. selection lists, checkboxes, radio buttons etc. You can also add pre-prepared lists of data (picklists) and add checkboxes to allow for certain tags ('indecipherable', 'no information', 'have doubts'). After creating a field it is necessary to map the field to the correct field in Specify and some fields will have a associated field that will need a pre-filled value. This can be access in the fields list under the mapping for each field.


<br>


#### Prepare project metadata

The project will be represented on the platform by:

1.	A title
2.	An abstract
3.	A description
4.	A cover image

The abstract is a short description of the project that will be displayed beneath the title and next to the cover image. The description is a longer description of the project that can be accessed on the platform by clicking “Read more”. The title, abstract and description should be provided in both English and Danish.
<br>

#### Important
While a project is ongoing it is important that the collection, which the project is pointing to, isn't updated or edited in Specify, as this could mean that the newest updates will be lost after synching with the Transcription Platform.
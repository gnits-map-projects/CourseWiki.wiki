I have received a couple of questions regarding the Survey Project. I will try to provide some clarification here by using an example.

## Description

A map surveying tool is used to collect spatial data about "something".
This "something" can be anything we like to investigate - e.g. pollution of lakes, tourist attraction, temples, power stations, schools, hospitals etc

## Example use case

#### Create Survey

1) Government health department decided to do and inventory/survey of all hospitals in a state. They like to understand how many hospitals exists, how many patients they can handle and how modern the hospital is

2) Manager clicks "Create New Survey" on the survey admin web page.     
Fills in:    
-Name of the Survey - "Hospital Survey in XXX"    
-Description - "Investigate the number of available hospitals, capacity and condition in state XXX"    
-Sets a dead line for the survey to be completed - 2017-03-15    
(Maybe he can specify what parameters to collect, in this case "capacity" and "condition". We do not need to do that)    

At this point we have an empty survey with name, description and instructions what to do. Think about the survey as "work instruction" or "parent" where we will store each survey item under

#### Add Survey Entry

The survey staff get on they motobikes and start visiting each hospital in the state.     
There will be multiple persons performing the actual survey and it often take several weeks.

3) When the survey staff reach a hospital they open the survey tool (on they computer or mobile phone)

4) They will see all available surveys in a list ("Hospital Survey in XXX" will be one of them)    
Several surveys might be done in parallel.

5) The user picks the correct survey depending on what they are investigating (in this case hospitals)

6) The user get a list of all entries already added for this survey (from other users visiting other hospitals)

7) User select "Add new entry"

8) User need to fill in the necessary information     
-Location (lat and long). You can grab the users current location from the computer/mobile phone or ask the user to put a pin on a map    
-Name (e.g. "Hospital XXX in ZZZZ")    
-Description    
-Fill in the survey specific attributes, in this case "capacity" and "condition"    
-Submit the item    

Continue to the next survey location (in this case hospital)

#### Generate report

After a couple of weeks the "Hospital survey" will contain multiple entries, one for each hospital visited.
Each entry will contain a location and the survey specific attributes (think about them as questions that should be investigated)

9) The survey is now completed and the manager open the admin web page    
He can see all entries in a list, he can click on one row to see more details of the captured data.    
He can also see all entries put in a map as pins. When he click a pin he will see more defaults of the captured data

10) Manager exports all entries for the survey to GeoJSON file and send to some data analysts

11) The analyst use an existing GIS app to open the GeoJSON file and look at the content.    
They can add other GeoJSON files containing other types of data to help them make recommendations. For instance add a file visualising the population of different paces in the state. They way they can see if the capacity of the hospitals covers the current population

## Summary

This was just one example. The survey can be about almost anything but it follows the same basic process:

1. Create a survey on the tool (think of it as a work instruction or project)
2. Employees will perform the survey buy visiting the items and creating a survey entry collecting all the data
3. Once the survey if done the manager will look a the collected data
4. Often the collected data is exported to a standard file format (GeoJSON)
5. Data is imported in an advanced GIS tool and other "layers" of information added to make conclusions and take decisions (e.g. we need to build on more hospital in area A, we need to add more capacity to hospital C)
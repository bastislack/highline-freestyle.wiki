# General

User preferences should be stored in the browsers local storage. This way no additional database or server is needed, we allow for the app to run offline and all the information is stored right on the users device. So far we primarily use this to store the users settings regarding external video embeds.

# Updating and retrieving embed preferences

At the time of writing the two video services used to embed videos are YouTube and Instagram. The user can select whether they want to allow either one or both of these services to embed videos. For the user these settings are displayed both where a video would be displayed and in the settings page.

On a programmatic level, the appropriate functions can be found in `src/util/trackingPreferences.ts`. The two functions are very short and should be self explanatory.
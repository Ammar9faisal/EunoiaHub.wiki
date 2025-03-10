# Overview

The FindHelp component is a key feature of the EunoiaHub application, designed to help users locate nearby therapists and mental health resources based on a Canadian postal code. It uses the Google Maps API (Places API, Routes API, Geocode API) to geocode postal codes, search for relevant services, and calculate distances. The component provides a user-friendly interface with input validation, loading states, and error handling, ensuring a seamless experience for users seeking support. NOTE: While the tool provides location-based resource suggestions, users are encouraged to verify the availability and suitability of services with a local professional.

# Components
* FindHelp Service (FindHelpServices.js)

The FindHelpServices.js file contains the logic for validating postal codes, geocoding, fetching nearby therapists via the Google Maps API, and calculating distances.

# Key Functions and Variables


***
-postalCodeRegex: RegExp
 A regular expression (/^[A-Za-z]\d[A-Za-z]\d[A-Za-z]\d$/) used to validate Canadian postal code format (e.g., A1A1A1).

-handleSearch(postalCode, setError, setResources, setLoading, isLoaded, loadError): void
Validates the postal code, geocodes it to latitude/longitude, searches for therapists within a 25km radius, and calculates distances using the Routes API.

-handleKeyPress(e, handleSearch): void
Triggers the handleSearch function when the Enter key is pressed in the input field.

# FindHelp Component (FindHelp.jsx)
 The FindHelp.jsx file contains the React component that renders the UI for searching and displaying nearby mental health resources.

# State Variables


***
-postalCode: string
 Stores the user-entered postal code (e.g., M5V 2T6).

-resources: array
 Stores the list of found resources (e.g., { id, name, type, address, distance }).

-error: string
 Stores error messages for display (e.g., invalid postal code, API failure).

-loading: boolean
 Indicates if a search is in progress, used to disable the input/button during API calls.

-isLoaded: boolean
 Tracks if the Google Maps API script has loaded (from useLoadScript).

-loadError: object
Stores any errors from loading the Google Maps API script.

# Key Functions

-searchHandler(): void
 Wraps handleSearch from the service, passing state setters and API status to initiate a search.

-Implicit Navigation: Uses useNavigate to provide a "Back to Dashboard" button.

# Styling (FindHelp.css)

The FindHelp.css file contains the styles for the FindHelp component, including layout for the search input, button, resource cards, and error messages.

# API Key generation

Replace your API Key with the 'KEY' keyword in the code. The API is not provide in the code for security purposes.
To generate;
1. Make a google cloud account
2. Start a new project
3. Open the project 
4. Add APIs: MAPS JavaScript API , Places API (New), Geocoding API, Routes API.
5. Make sure APIs are enabled 
6. Generate credentials
7. Copy the credential key and paste this key in place of key keyword.

# Conclusion
The FindHelp component and its supporting FindHelpServices.js module provide a robust solution for locating mental health resources in the EunoiaHub application. The component integrates seamlessly with the Google Maps API to deliver accurate location-based results, while the service layer handles validation, geocoding, and distance calculations. With a user-friendly interface, error handling, and mock data fallback, FindHelp ensures accessibility and reliability for users seeking support. Developers can easily extend this feature by adjusting API parameters (e.g., search radius, result count) or integrating additional data sources.

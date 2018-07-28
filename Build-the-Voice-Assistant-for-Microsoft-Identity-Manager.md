# Voice Assistant for Microsoft Identity Manager Overview

## Demo
[Demo Video](https://youtu.be/SKzqzNE_bPo) 

## Voice Assistant for Microsoft Identity Manager Build Overviews
* Part 1 (Intro, Cognitive Services) https://blog.darrenjrobinson.com/using-your-voice-to-search-microsoft-identity-manager-part-1/ 
* Part 2 (IoT Hub, Stream Analytics, Event Hub, Table Storage, Power BI https://blog.darrenjrobinson.com/using-your-voice-to-search-microsoft-identity-manager-part-2/ 

## The GitHub Repo Contents
This Repo contains 
* Deployment Scripts for the Azure Function App, Cognitive Services (LUIS), IoT Hub and Event Hub. 
* Azure PowerShell Function
* IoT Device Voice Assistant Python Script

## Build Guidance
This isn't a simple build. There are lots of elements to this solution. If you are to attempt this I recommend this approach;
* Build your Microsoft Identity Manager implementation (if you don't already have one), and then install and configured the Lithnet REST API for MIM Service
* Optional (recommended) is to then get  API Management configured
* Get API Keys for Cognitive Services and test integration using PowerShell as per the guides linked below. 
* Deploy an Azure Key Vault
* Deploy an Azure Function App and the Azure Function from this Repo.
* Test from the Azure Function to MIM via API Mgmt
* Build the IoT Voice Assistant (Seeed Respeaker)
* Create the IoT Hub and register the IoT Device
* Create a Power BI Workspace and configure Stream Analytics

### Prerequisites
The backend of the Voice Assistant for Microsoft Identity Manager is understandably Microsoft Identity Manager. You will need an implementation of Microsoft Identity Manager. The steps required to do that are detailed here https://docs.microsoft.com/en-us/microsoft-identity-manager/microsoft-identity-manager-deploy 
With MIM Deployed you will need to configure an Active Directory Management Agent and a MIM Management Agent as detailed here https://docs.microsoft.com/en-us/microsoft-identity-manager/install-mim-sync-ad-service 
Finally create users in your Active Directory Domain and sync them with the MIM Sync Server to the MIM Service. 
With MIM operational you will then need to install and configured the Lithnet Rest API for MIM. That is detailed in the posts below.
* Getting started with the Lithnet REST API for the Microsoft Identity Manager Service https://blog.darrenjrobinson.com/getting-started-with-the-lithnet-rest-api-for-the-microsoft-identity-manager-service/ 
* Implementing Azure API Management with the Lithnet Microsoft Identity Manager Rest API https://blog.darrenjrobinson.com/implementing-azure-api-management-with-the-lithnet-microsoft-identity-manager-rest-api/ 

I've used the Seeed Respeaker Core for my Voice Assistant. The ReSpeaker 2-Mics Pi HAT (for Raspberry Pi) should work too. 

### Deploy Azure Function App using the Deployment Script
Create an Azure PowerShell Function (using the sample script). You will need to update the script for your Key Vault that holds the LUIS API creds (and enable the Function App for the Key Vault), Azure API Management for MIM. 
More Details:
* Quickly creating and using an Azure Key Vault with PowerShell https://blog.darrenjrobinson.com/quickly-creating-and-using-an-azure-key-vault-with-powershell/ 
* Enabling and using Managed Service Identity to access an Azure Key Vault with Azure PowerShell Functions https://blog.darrenjrobinson.com/enabling-and-using-managed-service-identity-to-access-an-azure-key-vault-with-azure-powershell-functions/ 

### Deploy IoT Hub using the Deployment Script (or manually using guide below)
* Create an IoT Device https://blog.darrenjrobinson.com/automating-the-creation-of-azure-iot-hubs-and-the-registration-of-iot-devices-with-powershell-and-vs-code/ 

**Other Guides:**
* Utilising Azure Speech to Text Cognitive Services with PowerShell https://blog.darrenjrobinson.com/utilising-azure-speech-to-text-cognitive-services-with-powershell/ 
* Utilising Azure Text to Speech Cognitive Services with PowerShell https://blog.darrenjrobinson.com/utilising-azure-text-to-speech-cognitive-services-with-powershell/ 
* Sending Events from IoT Devices to Azure IoT Hub using HTTPS and REST https://blog.darrenjrobinson.com/sending-events-from-iot-devices-to-azure-iot-hub-using-https-and-rest/ 

### IoT Device Setup
My project uses the Seeed Respeaker v1 device. I set it up as per the Seeed Guides here https://github.com/respeaker/get_started_with_respeaker/blob/master/docs/ReSpeaker/QuickStart.md On your Respeaker device then upload the mimvoiceassistant folder from the GitHub Repo under the /respeaker_python_library folder in the Respeaker homedir ( ~/ ) 
The mimvoiceassistant folder contains the static audio files that are required along with the MIM-VoiceAssistant.py Python Script. 
The audio MP3 files are used when starting the Voice Assistant Service along with acknowledgement. For Startup and Searching both Male and Female audio files are provided. You can change the language, voice etc and drop in your own if desired.
* HelloMIMVoiceService<gender>.mp3 – Startup Audio
* Letmehavealook<gender>.mp3 – Acknowledgement of query Audio
* Yes-female – Wake Word acknowledged
All other audio is dynamic via Azure Cognitive Services based on query and responses. 
To start the MIM Voice Assistant on Respeaker from the mimvoiceassistant directory type “python MIM-VoiceAssistant.py”

**Changing the Wake Word**
My solution uses ‘Lithnet’ as the Wake Word. Lithnet is a series of awesome tools from Ryan Newington for Microsoft Identity Manager https://github.com/lithnet The Wake Word is used with Ryan’s permission. The MIM Voice Assistant also utilises the Lithnet Microsoft Identity Manager REST API 
Using the pronunciation dictionary tool from http://www.speech.cs.cmu.edu/tools/lextool.html I configured the dictionary.txt located in /usr/lib/python2.7/site-packages/respeaker-0.6.1-py2.7.egg/respeaker/pocketsphinx-data with the following to use Lithnet as the Wake Word
* LITHNET        L IH TH N AH T

and added the following to the keywords.txt file
* lithnet /1e-20/

In the MIM-VoiceAssistant.py Python Script on your Voice Assistant Device modify the following line for your Wake Work
* if mic.wakeup('lithnet'):



## Known Limitations
### 1. Author/publishing experience is not supported on Mobile

The tab where authors/creators of messages create a message is not supported on mobile. The recommended approach is to create the messages on the desktop only.

## FAQs

### 1. Are messages sent to guest users?
No. Guest users are excluded from receiving messages (inherited behavior since upstream v4.1.1). Note that they will still be able to view messages posted to a channel.

### 2. Does Company Communicator respond with a message to users who ask a question or reply to a message?
No, by default the bot only sends messages and does not respond with a message. The bot can be customized to reply with a custom message or connected to a knowledge base to respond with answers from the knowledge base.

### 3. Is it mandatory to choose multi-tenant account types while app registration?
**No — the opposite is true since 6.0.** ⚠️ Every Azure AD app registration this app uses (User bot, Author bot, Graph app) must be **single-tenant** (`AzureADMyOrg`), because Azure Bot Service no longer supports creating multitenant bots at all. Choosing a multi-tenant account type will make Bot Service resource creation fail during deployment. See [Single-tenant requirement](Single-tenant-requirement) for the full explanation and the pre-deployment checklist if you're upgrading an older, possibly multi-tenant installation.

### 4. How to clone the GitHub repository?
Please follow this [link](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository) for detailed instructions on cloning GitHub repository to create a local copy on your computer and sync between the two locations.

### 5. I'm using v4.1 Company Communicator. When I resync the Company Communicator, can I set up the v4.1 branch instead of main or v4.1.x?
**Not applicable to this fork.** `pgriziotti/company-communicator-reloaded` only has a `main` branch (plus in-progress feature branches) — there are no version-specific branches like `v4.x`/`4.1.5`. `Deployment/parameters.json`'s `gitBranch` parameter should stay set to `main`.

### 6. Can I change the app service plan without any issues? 
Yes, the app service plan can be changed to S1 without going for re-deployment. The recommended instance is S2 for better performance, however the app will work for S1 as well, provided the messages sent to limited users. 

### 7. When I export the results of a sent message the author bot on the desktop client shows "Go back to the main window to see this content". 
 ![Go Back To the Main Window](images/go_back_main_window.png)
 
 The issue seems specific to your Teams setup and not related to the Company Communicator app. 

### 8. I'm sending messages every week to more than 100k users, does CC supports this volume? Which strategy is suggested in this case? 
The versions below were validated for these volumes on the pre-6.0 architecture (classic in-process Functions, SAS-based Service Bus):

- 5.x supports 2 million messages (approximately). 
- 4.1.5 supports 100k messages (approximately). 

> ⚠️ **Not yet re-verified for 6.0.** This fork's modernization (isolated-worker Functions, Managed Identity-based Service Bus connections) has not been load-tested at these volumes. If you operate at this scale, see [Scale-app](Scale-app) and test in a staging environment before relying on these historical numbers.

### 9. Is it possible to use Linux over Windows in App service plan? 
The default app service plan for CC deployment is Windows, if you want to use Linux, then you need to customize the ARM template to deploy it using Linux and go for fresh installation with the customized version. 

### 10. How do I know the version of the app? 
![Version of the app](images/version_app.png)

### 11. Can I update the list of authors after deploying the app?
Yes, you can update the list of authors after deploying the Company Communicator app by going to the deployed Azure App Service.
1. Go to deployed Azure Resource Group -> Azure App Service.
2. Select the configuration blade from the Azure App service and update the **`AuthorizedCreatorUpns`** app setting value (note: singular "Creator", not "Creators").
3. Save and then restart the App.

    ![Update author list](images/update_author_list.png)

### 12. How to update the banner title and the logo?
You can update the banner title and the logo by updating the configuration in Azure app service

1. Go to deployed Azure Resource Group -> Azure App Service.
1. Select the configuration blade from the Azure App service and update the 'REACT_APP_HEADERIMAGE' and 'REACT_APP_HEADERTEXT' configuration values.

    ![Update banner](images/update_banner_title_logo.png)

1. Save the changes and restart the App Service.

    App setting changes take effect on restart — you do **not** need to go to 'Deployment Center' and click 'Sync' for this; that only re-pulls and rebuilds the application **code**, not its configuration, and is unnecessary (and slower) for a simple app setting change like this one.

### 13. Is it possible to format the message in the summary field?
Yes, you can use markdown tags for formatting the message in the summary. CC v5.2 and above versions support this feature, you can refer [here](https://docs.microsoft.com/en-us/adaptive-cards/authoring-cards/text-features) to know the list of styles supported.

### 14. Latest changes does not reflect after upgrading the app to latest versions?
Teams client default behavior is to use client app resources (js/css/ images) from teams cache. To reflect the latest changes please sign out and sign in again to the teams client or clear the teams cache with the steps mentioned [here](https://docs.microsoft.com/en-us/microsoftteams/troubleshoot/teams-administration/clear-teams-cache).

### 15. Does the app works in GCC/GCCH tenant?
⚠️ **Not supported as-is in this 6.0 fork.** The upstream community template's `GCC/` deployment templates have **not** been updated for the 6.0 single-tenant requirement — see [Single-tenant requirement](Single-tenant-requirement), which explicitly warns: "Never deploy `azuredeploy.legacy.json` or the `GCC/` templates as-is." Using them unmodified will fail or produce a misconfigured (multitenant) Bot Service. GCC/GCCH support would need the same single-tenant/Managed-Identity/Front-Door-Standard modernization applied to those templates first — not yet done in this fork.

### 16. How to change the author app tab name of Company Communicator?
It can be changed by selecting the rename option from the dropdown of company communicator tab. 
![Author app tab name change](images/tab_name_change_cc.png)

### 17. Does the app supports accessibility standards?
Company Communicator v5.4.1 (the upstream community-fork baseline this fork builds on) complied with Microsoft accessibility standards and guidelines for Web, Windows and Mac OS.

> ⚠️ **Not re-verified for 6.0.** The frontend's migration to TeamsJS v2 (see [What changed in 6.0](What-changed-in-6.0)) did not intentionally change any UI/accessibility behavior, but accessibility compliance has not been re-tested against this fork's modernized build.



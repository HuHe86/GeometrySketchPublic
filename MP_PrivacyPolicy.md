# Privacy Notice for GeometrySketch

*Last updated: 20 December 2026*

This privacy notice explains which data is processed when you use GeometrySketch, including live collaboration, make in-app purchases or subscribe, and obtain a school license.

## 1) Data Controller and Contact

The controller responsible for data processing initiated by the provider of GeometrySketch is:

**Hubert Heinz**  
Anton-Gäck-Straße 5  
85110 Kipfenberg  
Germany

**Email:** geometrysketch@outlook.de

The operators of the respective app stores, payment services, and external services you select are responsible for their own independent data processing.

## 2) General Information About the App

GeometrySketch is a drawing and geometry app. Drawings, documents, and settings are stored by the app locally on your device or in storage locations you choose.

GeometrySketch does not require a separate user account with the app provider. The app does not automatically transmit drawings or documents to the provider's own servers. The provider does not operate a server-side service for synchronizing this content or verifying store purchases.

The app does not contain its own advertising, tracking, or analytics features that transmit your usage behavior to the provider. For technical metrics that Google ML Kit sends to Google when you scan a QR code on Android, see Section 5.

This should be distinguished from:

- communication with the respective store to process purchases and verify entitlements;
- live collaboration with other devices on your local network that you start or join;
- storage, backup, and cloud services you select;
- exports, sharing, and support requests you initiate;
- independent processing by operating system and store providers.

## 3) Locally Stored Data

Depending on how you use the app, it stores or processes, in particular:

- drawings, documents, and any text or images they contain;
- app settings, such as language and display preferences;
- information about selected files and storage locations;
- generated export files, such as PDF and image files;
- purchase and license information used to unlock paid features;
- active usage time with a full version and information used to manage review requests, including the earliest time for another request.

Documents may contain personal data if you enter or import such content. The app processes this content to provide the features you use.

The following purchase and license information may be stored locally:

- the store used;
- whether a subscription is active;
- the product identifier;
- a purchase or transaction identifier, if provided by the store;
- an expiration date, if available;
- the time of the most recent status check.

If you import a school license, its contents are also stored locally in the app settings. The license file may contain, among other things, a name, an email address, an expiration date, and a digital signature.

Local processing serves to operate the app and provide or unlock its features. Where personal data is necessary to perform the agreement governing your use of the app, the legal basis is Article 6(1)(b) of the General Data Protection Regulation (GDPR).

## 4) File Access, Export, Sharing, and Clipboard

The app may use system features to open, import, save, export, and share files, as well as to access the clipboard.

When you share content, copy it to the clipboard, or save it to an external storage location, that content may become accessible to the apps or services you select, or to other applications authorized under your system settings.

In particular, saving files in a synchronized folder or with a cloud storage provider may cause those files to be transmitted to that provider's servers. Operating system backups may also include app data. Such transfers take place through the respective service, not through a cloud service operated by GeometrySketch.

Any further processing is governed by the privacy notices of the relevant providers.

## 5) Live Collaboration on the Local Network

With the optional live collaboration feature, you can edit a document together with other devices on your local network. The feature is only active when you start or join a session.

### Direct Connection Without the Provider's Servers

Devices connect directly over the local network. The device that starts the session (the "host") provides a local network service for this purpose. Neither a server operated by the provider nor a cloud service is used. The provider does not receive any content or other data from the session.

### Data Transmitted

Within a session, the following data in particular is transmitted between the host and participants:

- the parts of the document shared by the host (folders, pages, strokes, text, images, and coordinate systems), including the original file names or file paths stored in image elements;
- changes made by the person currently editing;
- transient live information from the person currently editing: the stroke being drawn, shape previews, the laser pointer, the position and settings of construction tools, and the page currently displayed;
- the display name, platform (for example, Android or Windows), role, and connection status of participants, as well as whether and since when they have raised their hand.

Raised hands are visible to all participants in the session. They remain until the person lowers their hand, the host resets it, or the person leaves the session; they are not stored afterwards.

Pages and folders that are not shared are not transmitted. Zoom and the visible area remain on each device.

You can choose your display name freely. On Windows and macOS, it initially is the device name; on other platforms, it is "GeometrySketch". If your device name contains your name, you can set a different display name.

### Visibility on the Network

So that sessions can be found, the host announces them on the local network (mDNS/Bonjour). This announcement contains the session name, the host's display name, a random session identifier, and the IP address and port. It is visible to all devices on the same network while the session is running.

The QR code and the displayed invitation also contain the host's IP addresses and a short-lived invitation code. Anyone who can see the QR code can use it to request to join.

### Protection of the Transmission

Joining requires the invitation code and, unless the host has enabled automatic approval, the host's confirmation. After joining, all messages are encrypted and protected against modification. While the connection is being established, the joining device's display name and platform are transmitted unencrypted. No method offers complete security; therefore, use collaboration on trusted networks where possible and leave automatic approval turned off.

### Copies on Other Devices

Participants save the shared content as a document on their device or add it to an existing document. These copies remain with them after the session ends; the host has no control over them. Therefore, only share content that participants are allowed to see and keep, and in particular no confidential student data.

Anyone who shares content containing other people's personal data in a session must ensure that this is permitted, for example under the school's rules.

### Locally Stored Data

For collaboration, the app stores the following locally:

- a random device identifier used only for collaboration, and your display name;
- while participating: credentials for reconnecting, the synchronization state, changes not yet confirmed by the host, and the storage location of the session document. This information is deleted when you leave, are removed from the session, or the session ends. If it is older than 12 hours, it is deleted the next time the app starts and is no longer used;
- where applicable, backup copies of changes that could not be synchronized, saved as documents in the documents folder.

### Permissions

The feature requires access to the local network. The camera is used to scan a QR code (Android and iOS). The camera image is analyzed only on the device and is not stored. Instead of scanning the QR code, you can also enter the address and invitation code.

### QR Scanner on Android: Google ML Kit

On Android, the app recognizes QR codes using Google ML Kit. The camera image is analyzed entirely on the device; images and recognized content are not sent to Google.

During use, however, ML Kit may contact Google servers, for example to receive bug fixes and model updates, and may transmit performance and usage metrics to Google. These include, in particular, device information (manufacturer, model, operating system version), the app's package name and version, a per-installation identifier, performance values, configuration, event types, and error codes. Google uses this data to measure performance, fix errors, improve ML Kit, and detect misuse. Processing outside the European Union or the European Economic Area, in particular in the United States, is possible.

Further information:

- **ML Kit:** https://developers.google.com/ml-kit/terms
- **Google:** https://policies.google.com/privacy?hl=en

On iOS, the QR scanner uses the operating system's built-in recognition.

### Legal Bases

Processing in connection with live collaboration serves to provide the feature you use; the legal basis is Article 6(1)(b) GDPR. The transmission of ML Kit metrics to Google is based on Article 6(1)(f) GDPR; the legitimate interest is providing reliable QR code recognition.

## 6) In-App Purchases and Subscriptions

Depending on the platform and availability, paid features may be purchased or subscribed to through the respective store:

- **Google Play** on Android;
- **Apple App Store** on iOS and macOS;
- **Microsoft Store** on Windows.

The app uses the respective platform provider's purchase and licensing interfaces for this purpose. These interfaces are also used to restore purchases and verify existing entitlements. A status check may take place when the app starts or when you initiate a refresh, not only when you make a new purchase.

The respective store and its payment service providers may process, in particular, account, purchase, payment, device, and technical connection data. The specific data processed depends on the store and the services it uses.

GeometrySketch receives the purchase and license information necessary to unlock the relevant features. Payment details such as complete credit card numbers or login credentials for your store account are not made available to the app.

The app does not transmit this purchase and license information to the provider's own servers for verification.

The provider may receive sales, settlement, and statistical reports through the stores' administrative interfaces. The scope of this information and whether it includes personal data depend on the respective store. Such reports are not equivalent to GeometrySketch independently recording your drawing activity or app usage behavior.

The following privacy policies apply, in particular, to the platform providers' independent processing:

- **Google:** https://policies.google.com/privacy?hl=en
- **Apple:** https://www.apple.com/legal/privacy/en-ww/
- **Microsoft:** https://privacy.microsoft.com/en-us/privacystatement

Store subscriptions are managed and canceled through the respective platform provider. Deleting the app or its local data does not automatically cancel a subscription.

### Store Reviews

You can voluntarily rate the app through the respective store. The app may ask users of a full version for a review after a certain amount of active use; you can also open the review option yourself through the feedback dialog. The automatic request lets you choose between a store review, feedback by email, and a later reminder. The respective store decides whether to display a native review request.

To manage and limit the frequency of automatic review requests, the app stores the accumulated active usage time with a full version, the status and time of the last initiated review request, and, where applicable, the earliest time for another request locally in the app settings. Following an initiated request or selection of feedback, another automatic request may be made no sooner than 180 days later. After selecting "Later" or dismissing the choice dialog, another request may be made no sooner than seven days later. This information is not transmitted to the store as part of the review request or to the provider's own servers. It generally remains stored until the app's data is deleted and may be included in device backups. To the extent that this processing concerns personal data, it is based on Article 6(1)(f) GDPR; the legitimate interest is obtaining feedback on the app while limiting the frequency of repeated review requests.

If you submit a review, the respective store processes, in particular, the star rating and any review text you enter, as well as store account information where applicable. Depending on the store and its settings, reviews may be published or made available to the provider through the store's administrative interface. The app does not receive feedback from the store on whether or what review you submitted. The respective store's privacy notice and functions govern the processing, publication, and deletion of the review.

## 7) School Licenses

School licenses are requested and purchased directly from the provider, outside the in-app purchase systems.

The following information is processed, in particular, to handle inquiries, prepare offers, issue invoices, and provide the license:

- the contact person's name;
- the school's or contact person's email address;
- the school's name and address;
- the total number of students, to determine the license price;
- invoice, payment, and correspondence data.

Only the total number of students is required. Lists of students' names or individual student usage data are not required to issue a school license.

Processing takes place to enter into and perform the license agreement and to comply with legal obligations. Where applicable, the legal bases are Article 6(1)(b) and (c) GDPR. The processing of contact persons' professional contact details may also be based on Article 6(1)(f) GDPR; the legitimate interest is communicating with the school and administering the agreement.

Email communication and payments are handled through the email and banking services used for those purposes. These services receive the data necessary to provide their respective services.

After import, the supplied license file is verified locally on the device using its digital signature and any expiration date it contains. Its contents are not transmitted to the provider's own license server for this verification.

If a school distributes the license file to authorized individuals, those individuals may be able to access the information it contains. The file should therefore only be shared within the intended group of authorized recipients.

## 8) Support and Contact

If you contact the provider by email, your email address, the contents of your message, and any attachments you submit are processed to handle your request.

Contacting the provider is voluntary. Please send only the information necessary for your request and avoid unnecessary personal data, particularly confidential student data.

Depending on the nature of your request, processing is based on Article 6(1)(b) or Article 6(1)(f) GDPR. The legitimate interest is handling inquiries and assisting you with using the app.

## 9) Statistical Information and Diagnostic Data

Operating system and store providers may process information about installations, devices, use of their platforms, and technical errors as part of their own services. This depends, among other things, on the platform, system settings, and the respective privacy options.

They may provide the app provider with statistical analyses or technical error reports. The app itself does not contain its own service for automatically transmitting drawings or documents to the provider as diagnostic data. For Google ML Kit metrics when scanning QR codes on Android, see Section 5.

Data collection by platform providers is governed by their respective privacy notices.

## 10) External Links and Services

The app may link to external websites or applications, such as GitHub, store pages, or social networks.

When you open such a link, the respective operator may process your IP address, browser or device information, and, where applicable, account information. The respective operator is responsible for this processing.

Depending on the provider, processing may take place outside the European Union or the European Economic Area. Information about recipients, processing locations, and any safeguards used for international transfers can be found in the privacy notice of the relevant service.

## 11) Retention and Deletion

Locally stored documents and export files generally remain stored until you delete them or they are removed by the respective storage service. App settings and locally stored license information may be changed or removed through updates, removal of a license, or deletion of the app's data.

Uninstalling the app does not necessarily remove all files. Exports you have saved, files in external folders, and backup copies may remain and may need to be deleted separately.

Contact and support data is retained only for as long as necessary to handle the request and, where applicable, protect legitimate interests.

Contract, invoice, and payment records are retained for the applicable statutory retention periods. They are subsequently deleted unless another legal ground requires their retention.

Data held by stores, cloud providers, backup services, and payment services is subject to those providers' own retention and deletion policies.

## 12) Your Rights

Subject to the applicable legal requirements, you have, in particular, the following rights against the respective controller:

- access to your personal data;
- rectification of inaccurate data;
- erasure;
- restriction of processing;
- data portability;
- objection to processing based on legitimate interests.

You may withdraw any consent you have given for the processing of personal data at any time, with effect for the future.

You also have the right to lodge a complaint with a data protection supervisory authority.

Requests concerning data processing by the provider of GeometrySketch can be sent to geometrysketch@outlook.de. For data independently processed by a store or another external service, please contact the respective operator.

The provider has no direct access to app content stored exclusively on your device.

## 13) Changes to This Privacy Notice

This privacy notice will be updated as necessary, for example if features or data processing activities change. We therefore recommend checking this page regularly for changes. Changes take effect upon publication.

Project Outline — Campus Laundry Availability Application
I. Project Description
The Campus Laundry Availability Application is an Android application intended to help students check the displayed status of campus washers and dryers before visiting a laundry room. Its core workflow is opening the app, reviewing machine status, and requesting an updated view with a Refresh button. The developer has reported that the application runs successfully in Android Studio; this report does not independently verify the code or data source.
II. Problem Addressed
Students may spend time walking to laundry rooms without knowing whether machines are available. A clear status interface can reduce unnecessary trips and help students plan laundry activities. Actual real-time accuracy depends on a verified data source; this report does not assume physical washer sensors or a live campus integration are installed.
III. Platform
The project targets Android and is developed in Android Studio. Android provides a native environment for layout design, event handling, and testing on compatible devices or emulators. Exact SDK level, implementation language, and supported Android versions must be confirmed from the project configuration before publication.
IV. Front-End and Back-End Support
The front end includes an availability display for washers and dryers, readable status labels, and a Refresh control. The back end is the status-provisioning logic or data source used by the current project. Because no project source code or database configuration was supplied for this report, a remote server, cloud database, and live synchronization cannot be represented as implemented. A future architecture could use an API and managed database to share updates across devices.
V. Functionality and User Flow
Primary use case: (1) launch the application; (2) read washer and dryer status; (3) tap Refresh; (4) review the updated display. Useful acceptance checks include successful launch, accurate presentation of available status values, responsive button behavior, readable labels, and appropriate behavior when status information is unavailable. The developer reports the current application works, but the specific test evidence should be attached separately if required.
VI. Design and Wireframes
The proposed wireframe uses a title at the top, a vertical list of washer/dryer status rows in the center, and a Refresh Status button at the bottom. Color should not be the only indication of availability: explicit labels such as Available and In Use improve accessibility. The wireframe is conceptual and should be compared against the actual Android Studio layout before submission.
VII. Version Changelog
Version 1 (previous): initial laundry availability interface; student-reported working. Version 2 (current): refresh button improvement; student-reported working. Documentation revision (current assignment): formal outline, README, Wiki draft, and presentation. Final submission (planned): verify source code and configuration, repeat functional tests, update GitHub, and package the required portfolio artifacts.
VIII. Required UI and Programming Components
The rubric lists button, image, canvas, invisible components (including sound), arrangements, and sensors, plus behaviors, event handlers with arguments, and variables. These must be checked in the actual application before marking them complete. Android Studio projects may use native equivalents rather than visual block-editor components; clarify the expected framework with the instructor if the rubric was designed for a block-based development tool. Do not add fake component claims to satisfy the rubric.
IX. Testing, Risks, and Quality
Test launch, washer/dryer status presentation, refresh action, device rotation, accessibility, and error handling. Risks include stale availability data, unclear status definitions, network failures if remote data is introduced, and privacy concerns if student accounts are later supported. Mitigations include explicit timestamps, visible errors, minimal data collection, and repeatable regression checks.
X. Repository, Wiki, and Portfolio
Push the Android Studio source project and README.md to the assigned GitHub Classroom repository. Publish the formal outline in the repository Wiki if the feature is enabled. Submit a downloaded README copy and its direct GitHub link. The rubric also requests an APK, ZIP, APK QR code, application name, and reflection; those binary deliverables cannot be created accurately without the actual build output. The repository and README links are listed below. The Wiki and release pages should be checked after publication.
XI. Investor Value Proposition and Roadmap
The application offers a focused convenience tool for a recurring campus need. The initial release prioritizes simple status visibility and refresh. Future possibilities include authenticated machine updates, automatic synchronization, accessibility enhancements, optional notifications, and campus facilities integration. These are proposals, not claims about existing features.
XII. Reflection
The project demonstrates how a narrowly defined user problem can guide interface design and iterative development. Moving from a basic availability screen to a refresh-enabled experience highlights the value of feedback, testing, and change documentation. Maintaining a README and Wiki makes the work easier to review, reuse, and extend.
GitHub links
- Repository: https://github.com/stacyjr19/CampusLaundryAvailability
- README: https://github.com/stacyjr19/CampusLaundryAvailability/blob/main/README.md
- Wiki: https://github.com/stacyjr19/CampusLaundryAvailability/wiki
- Releases (once published): https://github.com/stacyjr19/CampusLaundryAvailability/releases
References
- Android Developers. (n.d.). Guide to app architecture. https://developer.android.com/topic/architecture
- Android Developers. (n.d.). Build your first Android app. https://developer.android.com/get-started/overview
- GitHub Docs. (n.d.). About READMEs. https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes
- GitHub Docs. (n.d.). About wikis. https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis


## APK Download QR Code

<img width="1127" height="1127" alt="qr-code" src="https://github.com/user-attachments/assets/f44f922e-47ad-4a6b-a539-0c9206205823" />

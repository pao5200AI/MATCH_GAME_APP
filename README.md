# MATCH_GAME_APP
MATCH_GAME
1. Project Overview 
This project implements a fully-functional, high-performance Memory Matching Card Game built entirely with Dart and the Flutter declarative UI toolkit. The application features a dynamic 4 × 5 grid containing 10 unique pairs of modern fruit emojis arranged to challenge and evaluate user cognitive memory capabilities.
Key Engineering Highlights
Premium Theme & Visual Arts: Designed with a premium velvet-tech palette featuring Indigo Blue, Royal Violet, and Deep Cyber Pink cards with subtle container shadows, tailored for an executive presentation standard.
Responsive Layout Grid: Leverages native LayoutBuilder constraint filtering to calculate accurate aspect ratios on-the-fly, completely mitigating screen boundary breaks or yellow overflow lines across diverse screen sizes.
State Machine & Thread Safety: Implements strict asynchronous locks during card comparative analysis windows to prevent race conditions from rapid multiple-clicks.
Multi-Platform Capability: Architected to run flawlessly across Google Chrome (Web), Android Emulators, iOS Simulators, and physical smart devices.

2. Project Structure
The implementation follows standard cross-platform clean architecture principles to guarantee a strict Separation of Concerns within the Flutter development ecosystem.


MVVM Pattern:
Model (Data Layer): Handled via primitive reactive state blocks (_cardItems, _cardFlipped, _cardMatched) representing the raw mathematical data and configuration matrix of the 20 vector cards.
View (Presentation Layer): Implemented within the passive declarative rendering tree (GridView.builder and AnimatedContainer), which dynamically paints the responsive mesh layout and handles user flip animations.
ViewModel (State Controller): Managed within the unified reactive controller (_GameScreenState). It hoists core operational game loops, orchestrates atomic user interaction payloads (_onCardTap), and runs precision .withValues(alpha: ...) color mappings to ensure a warning-free compilation pipeline.

3. Configuration & Setup
3.1 Prerequisites
Flutter SDK: Version 3.22.0 (or newer) operating on the stable official deployment channel.
Integrated Development Environment (IDE): Android Studio Panda 4 (2025.3.4) or newer / VS Code with official Flutter/Dart plugins activated.
Rendering Asset Support: Material Design system vector font configurations.
3.2 Deploying and Running the Solution
Follow these exact CLI instructions to fetch dependencies and compile the target binary executable:
Synchronize Package Schemas:
Open your integrated terminal inside the project root folder and execute the command below to fetch all required libraries: flutter pub get
Execute Cross-Platform Compilations:
Select your desired hardware Target Device from your Android Studio toolbar dropdown and initiate the compiler loop:
To run via Desktop Web Client (Chrome): flutter run -d chrome
To deploy directly on Connected Physical Mobile Hardware (+2 Points Criteria): flutter run -d <YOUR_DEVICE_ID>



4. Hardware Compatibility & Verification Results
To maximize cross-environment assurance metrics, the codebase has been deployed and verified on Actual Physical Mobile Phone Hardware (alongside Chrome web viewports) to satisfy the extra credit adjustment rules:
Rendering Performance: The declarative Flutter drawing loop maintains a sustained framework refresh pace under hardware-accelerated pipelines.
Responsive Integrity: Aspect ratios scale perfectly to native true physical pixels. The container matrix scales smoothly when shifting from portrait mobile bounds to multi-window landscape desktop viewports.
Memory Management: Disposes timers cleanly during screen transitions, preserving efficient memory allocation metrics during prolonged gameplay loops.

5. App Functionality & Screenshots
5.1 Game Telemetry Dashboard
The game interface loads a custom styled app bar featuring an isolated leading backward-navigation utility. The right-hand side acts as a dynamic scoreboard tracking verified matching points in real-time.
5.2 Dynamic Matrix Grid & Interaction Pipeline
The core 4 × 5 grid contains 20 multi-colored card backings overlaid with central interactive question mark anchors.
Tapping an unrevealed card flips it around using a sleek 300ms geometric transition to display the hidden emoji.
If two consecutive cards match, the state controller sets their status to permanently revealed and locks them down with an elegant semi-transparent velvet fading effect.
If a mismatch occurs, the engine initiates an internal 1-second delay timer to let the user memorize the layout before automatically flipping them back to the card backs.
Clicking the lower Restart anchor instantly re-shuffles the items array, resets the point telemetry counters to 0, and cleanly re-animates all grid cards back to their unrevealed states.
Screenshots on physical Android Device:



6. GitHub Code Link
https://github.com/pao5200AI/MATCH_GAME_APP


Welcome to the OCR-Study-Assistant Wiki!

Android App Project Outline
1. Project Description
This AI OCR Study Assistant is a mobile application designed to help students turn their handwritten notes into a digital file, use AI tools to summarize key points, and if needed, generate flashcards to then use to study with. It will use Optical Character Recognition (OCR) and AI Natural Language Processing (NLP), to accomplish these two main tasks, hopefully making studying much easier for students who prefer to take notes physically.
2. Problem Addressing
Students often struggle with organizing their physical notes, being able to summarize the main ideas, and ultimately creating effective study materials. Manually looking through physical notes to study is incredibly time-consuming and inefficient. This app solves these issues by automating this process by generating detailed summaries and providing AI study assistance. 
_It is important to note that this app plans to use AI only as a study tool, instead of a form of violating academic integrity, as it will only have the ability to summarize notes that were already taken to make the process easier._
3. Platforms
This is a Mobile Application, specifically geared towards Android devices. I do not know the difficulty of making a cross-platform app, but it could be used also for iOS. Cloud platforms often cost money, and I plan to keep this app free to use, but if I find a cloud solution that offers free plans, I may incorporate that functionality to add backup features or more fluid cross-platform features. 
4. Front/Back End Support
I plan to use some specific tools and back-end support to accomplish these tasks. To possibly allow for cross-platform features, python has a tool called “flutter.” There are many tools to allow for the AI API functionality/handling, specifically request tool in python as well as nodejs. To scan and read the camera, google as a tool called Google Cloud Vision, and python has a tesseract OCR tool. Lastly, the AI I plan on using fully depends on the free usage. I could use DeepSeek, OpenAI, or Ollama. 
5. Functionality
There are key features that must be in this application. First, there must be OCR Scanning, which will allow the app to access the camera to transform handwritten text into digital text. Second, the app must have AI Summarization, which uses AI tools to summarize key points from the scanned text. Also using AI, there must be the ability to create flashcards to use for studying. Lastly, there must be a way to save everything on the device.
6. Design (Wireframes)
The design of the app will be very simplistic, with a home screen that allows the users to select an option to scan notes and see past scanned notes. 
** If the user selects the scan notes options, it will open the camera and direct the user to take an image of the notes, offering multiple images in case there are multiple pages of notes. Once the user is satisfied with the images, they can scan them which will either give them an option to save the documents, summarize them, or create flash cards on them. **
* a. If the user saves, it will ask for a name and then save them locally
* b. If the user summarizes them, it will generate a summary at the bottom of the digitized original text, covering key points. This screen will be a note editor, which will allow the user to manually add or edit the notes
* c. If the user creates flash cards, it will lead to another screen which shows the flashcard questions in an interactive style, which allows the user to “flip” a card to show the answer
**If the user selects the past notes option, they will be able to see any past notes they have scanned, which they can then select a note document by their name, which will lead them to a similar screen as shown by section “b.” above. Once here, the user can access the interactive flashcards, and could re-generate a summary of the notes.**
7. GitHub Integration
* Create a GitHub repository to document project development
* Maintain a README file outlining app description, tech stack, and progress
* Use GitHub Wiki for feature documentation and updates


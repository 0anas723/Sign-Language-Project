 Sign Language Translation System 

 About the Project

A web-based Sign Language Translation System designed to help deaf and hard-of-hearing people understand spoken content through sign language animation.

The system allows users to upload a video and automatically converts its spoken audio into sign language using a 3D animated avatar.

How It Works

1. Video Upload: Users upload a video to the website.
2. Audio Extraction: The system extracts audio from the uploaded video.
3. Speech-to-Text: AI converts the extracted speech into written text.
4. Text-to-Sign: The text is processed and mapped to corresponding sign language gestures.
5. Motion Generation: Each sign is converted into animation commands.
6. 3D Avatar Animation: The motion commands are applied to a 3D avatar using Blender.
7. Video Integration: The animated avatar is integrated into the original video to produce the final translated video.

 AI-Powered Motion Generation

 The Biggest Challenge

During development, one of the biggest challenges was the lack of ready-made sign language motion files and animation commands for the 3D avatar.

 My Solution

To overcome this limitation, I developed an AI-assisted motion extraction approach.

Instead of relying on existing animation files, I recorded videos of myself performing different sign language gestures from various positions and angles.

I then developed a system to analyze these videos, extract the required movements, and convert them into structured motion commands.

Each extracted movement was saved as a separate, named animation file, allowing the system to retrieve and apply the corresponding movement whenever needed.

This approach allowed me to build a custom sign language motion library from scratch using AI-assisted motion extraction.

  Technologies Used

- Python – Backend development and processing.
- Flask – Web application framework.
- OpenAI Whisper – Speech recognition and transcription.
- Blender – 3D avatar animation and motion application.
- FFmpeg – Audio and video processing.
- HTML, CSS, JavaScript – Frontend development.
- AI-Assisted Motion Extraction – Extracting and generating custom sign language motion data.

  Project Goal

The main goal of this project is to improve accessibility and communication for deaf and hard-of-hearing people by bridging the gap between spoken language and sign language through artificial intelligence and 3D animation.


Developed as a Graduation Project  
Developer: Anas Hussein Al-Sbaihat

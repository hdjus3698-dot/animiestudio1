# Anime Forge

Build a complete, modern AI Anime Video Generator web application called AnimeForge AI.

MAIN PURPOSE

Create a website where a user can enter a simple prompt describing an anime story and generate a complete anime episode from it.

The user should be able to request videos ranging from 1 minute up to 40 minutes. For long videos, the system must automatically divide the story into scenes/episodes internally, generate each scene, maintain continuity, and combine everything into one final video.

Example user prompt:

"Create a 30-minute fantasy anime about a weak teenager who discovers an ancient power, joins an academy, makes friends and enemies, and eventually fights a powerful demon."

The AI should transform that single prompt into a complete anime production.

CORE WORKFLOW

Create this workflow:

User enters an anime story prompt.

User chooses desired video duration:

1 minute

5 minutes

10 minutes

20 minutes

30 minutes

40 minutes

User chooses anime visual style.

User chooses language.

User optionally enters character descriptions.

AI generates a complete screenplay from the prompt.

AI automatically creates:

Story structure

Episodes/chapters

Scenes

Dialogue

Character descriptions

Locations

Camera directions

Action sequences

Background descriptions

Sound effects

Music cues

Generate character reference sheets so characters remain visually consistent throughout the video.

Generate scene images/video clips.

Generate character voices and dialogue.

Generate background music and sound effects.

Synchronize voices, music, sound effects and animation.

Automatically stitch all generated scenes together.

Produce the final anime video.

Allow the user to preview and export the finished video.

AI STORY ENGINE

Create an AI story-planning system.

The AI should analyze the user's prompt and create a detailed production plan before generating video.

For example:

Project
→ Episode
→ Chapter
→ Scene
→ Characters
→ Dialogue
→ Camera
→ Animation
→ Voice
→ Sound
→ Final composition

For a 40-minute video, automatically create enough scenes to cover the requested duration.

Do NOT try to generate a 40-minute video as one single AI video-generation request. Generate manageable clips/scenes and combine them automatically.

CHARACTER CONSISTENCY

This is extremely important.

Create a character database for every project.

Each character should have:

Name

Age category

Personality

Hair

Eyes

Clothing

Body/build description

Voice

Abilities

Character reference image

Color/style information

Relationship with other characters

Whenever a new scene is generated, the system should reuse the character's reference information so the character remains consistent.

Characters should not randomly change hairstyle, clothing, face, colors or appearance between scenes unless the story specifically requires it.

ANIME STYLE

Provide selectable visual styles such as:

Modern Japanese anime

Shonen anime

Fantasy anime

Dark fantasy anime

Cyberpunk anime

School anime

Romance anime

Adventure anime

Action anime

Magical anime

Original anime style

Also allow:

Custom Style Prompt

where users can describe their desired visual style.

Do not copy copyrighted characters or reproduce an existing anime exactly. The system should generate original characters and original worlds.

VIDEO GENERATION

Design the application so it can connect to external AI video-generation APIs.

Create a clean provider abstraction so different video-generation providers can be added later.

The architecture should support:

Text-to-video

Image-to-video

Character reference images

Scene generation

Video continuation

Video interpolation where supported

Do not hard-code the application to one provider.

Create a provider/service layer such as:

VideoProvider
ImageProvider
VoiceProvider
MusicProvider
LLMProvider

This will allow API providers to be changed without rebuilding the entire application.

VOICE GENERATION

Each character should have a consistent voice.

The system should generate:

Character dialogue

Narration

Different voices for different characters

Emotional delivery

Appropriate pauses

Voice timing

Allow users to select:

Male voice

Female voice

Narrator

Voice style

Language

Emotion

Create the architecture so a TTS API can be connected later.

MUSIC AND SOUND

Automatically generate or select appropriate:

Background music

Battle music

Emotional music

Suspense music

Intro music

Outro music

Environmental sounds

Action sound effects

The system should synchronize audio with the generated scenes.

SCENE EDITOR

Create a visual scene editor.

Each scene should display:

Scene number

Scene duration

Scene description

Characters

Dialogue

Background

Camera movement

Generated video

Voice track

Music

Sound effects

Allow the user to:

Regenerate a scene

Edit the scene prompt

Change dialogue

Change character

Change voice

Change duration

Regenerate video

Reorder scenes

Delete scenes

Add scenes

PROJECT DASHBOARD

Create a professional dashboard showing:

My Projects

Create Anime

Recent Projects

Drafts

Completed Videos

Generation Progress

Saved Characters

Settings

Each project should have:

Project title

Description

Duration

Status

Number of scenes

Creation date

Progress percentage

GENERATION PROGRESS

Because long anime generation can take time, create a real-time production dashboard.

Show progress such as:

Story generation: Complete
Character design: Complete
Scene planning: 18/32
Animation: 12/32
Voice generation: 20/32
Sound design: 15/32
Video assembly: Processing

Use a progress bar and estimated remaining work.

USER INTERFACE

Make the website look like a professional AI creative studio.

Use:

Dark cinematic interface

Modern dashboard

Smooth animations

Large anime preview area

Beautiful cards

Responsive layout

Desktop and mobile support

Clean typography

Professional navigation

Generation status indicators

Main homepage should contain:

Hero section:

"Turn Your Imagination Into Anime"

Subtitle:

"Create original anime stories, characters and cinematic episodes with AI."

Large prompt box:

"Describe the anime you want to create..."

Buttons:

"Create Anime"
"Explore Projects"

CREATE ANIME PAGE

Include:

Story Prompt
Duration
Anime Style
Language
Aspect Ratio
Quality
Character Settings
Voice Settings
Music Settings

Primary button:

Generate Anime

Before starting expensive generation, show the generated production plan and allow the user to approve it.

IMPORTANT LONG VIDEO SYSTEM

For 30–40 minute videos, create an intelligent production pipeline.

Example:

User Prompt
↓
AI Story Generator
↓
40-Minute Screenplay
↓
Scene Breakdown
↓
Character Bible
↓
Location Bible
↓
Scene Prompts
↓
Image/Video Generation
↓
Voice Generation
↓
Music/SFX
↓
Scene Assembly
↓
Final Video

The application should automatically determine how many scenes are required based on the requested duration.

BACKEND

Create a secure backend architecture.

Never expose private API keys in frontend code.

Use environment variables for:

LLM API keys
Video API keys
Image API keys
Voice API keys
Storage credentials

Create database structures for:

users
projects
characters
episodes
scenes
scene_assets
voices
generation_jobs
videos
api_usage

Use authentication and user-specific project storage.

JOB QUEUE

Long video generation should run as background jobs instead of blocking the browser.

Create a generation-job architecture with statuses such as:

queued
processing
completed
failed
cancelled

Allow users to leave the page while generation continues.

When they return, they should see the current progress.

ERROR HANDLING

If a scene fails to generate:

Automatically retry when appropriate.

Show the failed scene.

Allow manual regeneration.

Do not restart the entire project.

If one API provider fails, clearly show the error and preserve already generated assets.

VIDEO ASSEMBLY

Create a backend service responsible for combining:

Video clips
Voice tracks
Music
Sound effects
Subtitles

into a final video.

The final output should support:

MP4
1080p where supported
16:9
9:16
1:1

Allow subtitles to be enabled or disabled.

SUBTITLES

Automatically generate subtitles from character dialogue.

Allow:

English

Spanish

French

Portuguese

Other supported languages

The subtitle system should synchronize text with dialogue.

DATABASE AND STORAGE

Store generated assets safely.

Every project should maintain relationships between:

Project → Characters → Scenes → Assets → Audio → Final Video

Use cloud storage for large video files rather than storing large files directly inside the database.

BILLING-READY ARCHITECTURE

Do not require payment to use the basic prototype.

However, structure the application so subscription plans can be added later.

Possible plans:

Free
Creator
Pro

Track generation usage so future limits can be implemented.

IMPORTANT DEVELOPMENT REQUIREMENT

Build the application as a REAL working full-stack application, not merely a landing page or mockup.

Where an external AI API is required but no API key is available, create a clean provider interface and a clearly marked demo/mock provider so the application can still be tested.

Do not pretend that a mock generated video is real AI generation.

Create clear environment-variable instructions showing where API keys should be added.

FINAL RESULT

The finished website should allow a user to:

Enter one anime idea.

Choose 1–40 minute duration.

Generate the story.

Generate characters.

Generate scenes.

Generate animation.

Generate voices.

Generate music and sound.

Automatically assemble the scenes.

Preview the complete anime.

Edit individual scenes.

Regenerate scenes.

Export the finished video.

Prioritize a clean architecture, scalability, API-provider flexibility, character consistency, long-video scene orchestration, and a professional user experience.

Start by building the complete frontend, backend architecture, database schema, authentication, project dashboard, anime creation workflow, scene editor, generation-job system, and provider interfaces. Make the application functional and clearly identify any external API integrations that require API keys.

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://chrono-anime-gen.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/80d562b9-721c-4c3d-99be-80fcc3c422f8).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```

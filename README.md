# BroadcastArchiveSplitter
Takes a VHS rip or tv broadcast video file, Transcribes it, Indexes it, identifies each piece, and makes separate video files, auto naming them. You end up with a folder of videos, an excel sheet of data about each, and timestamps of the original video.
Broadcast Archive Builder

Broadcast Archive Builder is an offline-first application for identifying, cataloging, and extracting television commercials, station breaks, and other broadcast media from digitized recordings.

The program combines video analysis, speech recognition, transcript processing, metadata generation, and clip extraction into a single workflow while keeping all processing on your own computer by default.

Installation

The installer downloads and configures the software required for Broadcast Archive Builder to function. Most of these components are industry-standard tools that perform one specialized task extremely well.

Dependency	Purpose
Python 3.13+	Runs the application and processing pipeline.
FFmpeg	Extracts audio, analyzes video, detects blank sections, and creates the final commercial clips without re-encoding whenever possible.
FFprobe	Reads video metadata such as duration, frame rate, codecs, and timestamps.
Faster-Whisper	Performs local speech-to-text transcription using OpenAI's Whisper architecture. Supports both CPU and NVIDIA GPU acceleration.
OpenPyXL	Generates the Excel spreadsheets containing clip information and transcripts.
NumPy	High-performance numerical processing used throughout the pipeline.
OpenAI (optional)	Provides AI-assisted commercial identification and filename generation when enabled. Transcript text only is sent.
Pydantic	Validates structured responses returned by the optional AI naming system.

All required Python packages are installed automatically by Install_Dependencies.bat.

Processing Pipeline

The program processes each recording through several independent stages. Each stage produces reusable output that can be reviewed or reused without repeating earlier work.

Stage 1 — Boundary Detection

The recording is scanned for periods of silence, black frames, and scene transitions.

These boundaries are used to separate programming from commercial breaks and to divide long recordings into manageable regions.

Output

Content regions
Blank regions
Region timestamps
Stage 2 — Speech Recognition

Each content region is transcribed independently using Faster-Whisper.

Because regions are processed separately, transcription can be resumed without repeating completed work.

If an NVIDIA GPU is available, GPU acceleration is used automatically. Otherwise, the program falls back to CPU processing.

Output

Region transcripts
Word-level timestamps
Combined transcript
Subtitle (.srt) files
Stage 3 — Commercial Identification

The transcript for each region is analyzed using the local RecognitionDatabase.

The database contains advertisers, brands, products, retailers, media titles, and common commercial terminology.

The RecognitionDatabase is completely static and read-only during processing.

If enabled, regions with low identification confidence may optionally be sent to the OpenAI API for additional filename suggestions. Only transcript text is transmitted.

Output

Advertiser
Brand
Product or service
Campaign or title
Category
Confidence score
Canonical filename
Stage 4 — Timeline Generation

The identified information is merged with the detected boundaries and transcript timing to produce a complete timeline of the recording.

This timeline becomes the master reference used throughout the remainder of the pipeline.

Output

CSV
Excel workbook
JSON project data
Stage 5 — Clip Export

Each identified commercial is extracted directly from the original recording using FFmpeg.

The application displays overall progress along with the current clip being generated.

Whenever possible, clips are copied without re-encoding to preserve original quality and maximize processing speed.

Output

Individual commercial clips
Descriptive filenames
Organized output folders
RecognitionDatabase

Broadcast Archive Builder uses a compiled SQLite database for commercial recognition.

Unlike a traditional machine-learning model, the RecognitionDatabase is a curated knowledge base containing advertisers, brands, products, media titles, categories, retailers, and common aliases.

The runtime database is opened in read-only mode.

Any additions or corrections should be made to the JSON source files and then rebuilt using:

build_recognition_database.py

This ensures that processing remains deterministic and repeatable.

Optional AI Naming

Broadcast Archive Builder can optionally use OpenAI to identify commercials that cannot be confidently recognized by the local RecognitionDatabase.

Three operating modes are available:

Local Only – Uses only the RecognitionDatabase.
Local + AI for Unknowns – Uses OpenAI only when local confidence falls below a configurable threshold.
AI for All – Uses OpenAI for every commercial.

AI-generated identifications are cached locally and never modify the RecognitionDatabase.

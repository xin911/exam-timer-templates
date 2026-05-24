# Exam Timer Templates

Template repository for exam timer announcements, including:
- Exam configuration templates (JSON)
- Pre-recorded MP3 audio files (Chinese, English, etc.)

## Structure

```
exam-timer-templates/
├── index.json           # Template index
├── templates/
│   ├── cet4.json        # CET-4 template
│   └── cet6.json        # CET-6 template (TODO)
│   └── ...              # More templates
├── audio/
│   ├── zh/              # Chinese audio files
│   │   ├── README.md    # Naming convention & requirements
│   │   └── *.mp3        # Audio files (to be added)
│   ├── en/              # English audio files (TODO)
│   └── ...
└── README.md            # This file
```

## Usage

The exam-timer Flutter app fetches templates and audio files from this repository:
- Templates: `https://raw.githubusercontent.com/xin911/exam-timer-templates/main/templates/{template_id}.json`
- Audio: `https://raw.githubusercontent.com/xin911/exam-timer-templates/main/audio/{lang}/{audio_file}.mp3`

Audio files are cached locally in the app's Library/Sounds/ directory (iOS) for notification sounds.

## Template Format

See `templates/cet4.json` for example. Key fields:
- `id`: Template identifier
- `name/nameEn`: Display name
- `duration`: Total duration in minutes
- `prepDuration`: Preparation time in minutes
- `announcements`: List of announcement points with `audioFile` mapping
- `prepAnnouncements`: Preparation phase announcements

## Contributing

Feel free to add more exam templates and audio files via PR.

## License

MIT
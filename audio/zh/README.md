# Audio Files (Chinese / 中文)

This directory contains pre-recorded MP3 audio files for exam timer announcements in Chinese.

## File Naming Convention

- `cet4_start.mp3` - CET-4 考试开始
- `cet4_30min.mp3` - CET-4 距考试结束还有30分钟
- `cet4_10min.mp3` - CET-4 距考试结束还有10分钟
- `cet4_5min.mp3` - CET-4 距考试结束还有5分钟
- `cet4_end.mp3` - CET-4 考试结束

Generic files (used by other templates):
- `generic_start.mp3` - 考试开始
- `generic_30min.mp3` - 距考试结束还有30分钟
- `generic_10min.mp3` - 距考试结束还有10分钟
- `generic_5min.mp3` - 距考试结束还有5分钟
- `generic_end.mp3` - 考试结束

Preparation phase files:
- `prep_check.mp3` - 请检查试卷
- `prep_fill.mp3` - 填写姓名准考证号
- `prep_pencil.mp3` - 选择题用2B铅笔
- `prep_pen.mp3` - 非选择题用黑色签字笔
- `prep_end.mp3` - 准备时间即将结束

## iOS Requirements

- **Format**: MP3, M4A, or WAV
- **Duration**: Maximum 30 seconds
- **Location**: App's Library/Sounds/ directory
- **Name**: File name without extension (e.g., "cet4_30min")

## Android Requirements

- **Format**: MP3, WAV, or OGG
- **Location**: res/raw/ or app's files directory
- **Name**: File name without extension (lowercase, alphanumeric)

## Contributing

To add new audio files:
1. Record clear announcements in Chinese
2. Ensure duration ≤ 30 seconds
3. Export as MP3 (recommended bitrate: 128kbps)
4. Name according to convention above
5. Submit via PR or issue
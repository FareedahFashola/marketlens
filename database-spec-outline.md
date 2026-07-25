# MarketLens Database Specification v1.0 (Outline)

This document will be the canonical database specification.

## Planned entities
- User
- UserProfile (under review)
- Topic
- Module
- Lesson
- LessonSection
- LessonSectionProgress
- Quiz
- QuizQuestion
- QuizAttempt
- Asset
- Watchlist
- WatchlistAsset
- Scenario
- ScenarioRun
- Conversation
- ConversationMessage

## Design decisions
- UUID primary keys
- PostgreSQL enums
- External market data (not stored)
- Support system and user-created scenarios
- AI conversations can be archived/deleted
- Flexible lesson sections with content_type

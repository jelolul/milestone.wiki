# Methods
| Method | Description | Since |
| ------ | ----------- | ------------- |
| AchievementManager.unlock_achievement(achievement_id: String) | Unlocks the achievement with the given ID. | 1.0 |
| AchievementManager.is_unlocked(achievement_id: String) | Returns `true` if the achievement is unlocked. | 1.0 |
| AchievementManager.progress_achievement(achievement_id: String, progress_amount: int) | Progresses the achievement with the given ID using the specified progress amount. | 1.0 |
| AchievementManager.progress_group(group_id: String, progress_amount: int) | Progresses all achievements in the group using the specified progress amount. | 1.1 |
| AchievementManager.get_progress(achievement_id: String) | Returns the progress of the achievement. | 1.0 |
| AchievementManager.get_achievements_by_group(group_id: String) | Returns a list of achievements in the group. | 1.1 |
| AchievementManager.reset_achievements() | Resets all achievements. | 1.0 |
| AchievementManager.reset_achievement(achievement_id: String) | Resets the achievement with the given ID. | 1.0 |
| AchievementManager.unlock_all_achievements() | Unlocks all achievements. | 1.0 |

# Signals
| Signal | Arguments | Description | Since |
| ------ | --------- | ----------- | ----- |
| achievement_unlocked | `achievement_id: String` | Emitted when an achievement is unlocked either directly or through progress. | 1.0 |
| achievement_progressed | `achievement_id: String, progress_amount: int` | Emitted when an achievement is progressed. | 1.0 |
| achievement_reset | `achievement_id: String` | Emitted when an achievement is reset. | 1.0 |
| achievements_reset | | Emitted when `reset_achievements()` is called. | 1.0 |
| achievements_loaded | | Emitted when achievements have finished loading from file. | 1.0 |
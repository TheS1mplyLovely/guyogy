package com.example.data

import android.content.Context
import androidx.room.*
import kotlinx.coroutines.flow.Flow

// ==========================================
// ROOM ENTITIES
// ==========================================

@Entity(tableName = "daily_stats")
data class DailyStats(
    @PrimaryKey val date: String, // format: YYYY-MM-DD
    val screenTimeSeconds: Long = 0,
    val mentalRecoveryScore: Int = 100,
    val cognitiveFlexibilityScore: Int = 100,
    val interventionCount: Int = 0
)

@Entity(tableName = "interventions")
data class Intervention(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val timestamp: Long = System.currentTimeMillis(),
    val appName: String,
    val actionTaken: String, // e.g. "Completed 30s Challenge", "Postponed"
    val success: Boolean
)

@Entity(tableName = "reaction_times")
data class ReactionTime(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val timestamp: Long = System.currentTimeMillis(),
    val reactionTimeMs: Long,
    val correct: Boolean,
    val difficulty: String // e.g. "EASY", "MEDIUM", "HARD"
)

@Entity(tableName = "challenges")
data class Challenge(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val timestamp: Long = System.currentTimeMillis(),
    val name: String,
    val durationSeconds: Int,
    val completed: Boolean
)

@Entity(tableName = "user_settings")
data class UserSettings(
    @PrimaryKey val id: Int = 1, // Single-row configuration
    val dailyScreenTimeLimitMinutes: Int = 120,
    val selectedApps: String = "Instagram,TikTok,YouTube Shorts,X", // Comma-separated app names
    val isAccessibilityEnabled: Boolean = false,
    val isOverlayEnabled: Boolean = true,
    val firstTimeUser: Boolean = true
)

// ==========================================
// DATA ACCESS OBJECT (DAO)
// ==========================================

@Dao
interface NeuroDao {
    // Daily Stats
    @Query("SELECT * FROM daily_stats ORDER BY date DESC")
    fun getAllDailyStats(): Flow<List<DailyStats>>

    @Query("SELECT * FROM daily_stats WHERE date = :date LIMIT 1")
    suspend fun getDailyStatsForDate(date: String): DailyStats?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertDailyStats(stats: DailyStats)

    // Interventions
    @Query("SELECT * FROM interventions ORDER BY timestamp DESC")
    fun getAllInterventions(): Flow<List<Intervention>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertIntervention(intervention: Intervention)

    // Reaction Times (Stroop Tests)
    @Query("SELECT * FROM reaction_times ORDER BY timestamp DESC")
    fun getAllReactionTimes(): Flow<List<ReactionTime>>

    @Query("SELECT * FROM reaction_times ORDER BY timestamp DESC LIMIT :limit")
    suspend fun getRecentReactionTimes(limit: Int): List<ReactionTime>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertReactionTime(reactionTime: ReactionTime)

    // Challenges
    @Query("SELECT * FROM challenges ORDER BY timestamp DESC")
    fun getAllChallenges(): Flow<List<Challenge>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertChallenge(challenge: Challenge)

    // User Settings
    @Query("SELECT * FROM user_settings WHERE id = 1 LIMIT 1")
    fun getUserSettingsFlow(): Flow<UserSettings?>

    @Query("SELECT * FROM user_settings WHERE id = 1 LIMIT 1")
    suspend fun getUserSettings(): UserSettings?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertUserSettings(settings: UserSettings)
}

// ==========================================
// DATABASE SETUP
// ==========================================

@Database(
    entities = [
        DailyStats::class,
        Intervention::class,
        ReactionTime::class,
        Challenge::class,
        UserSettings::class
    ],
    version = 1,
    exportSchema = false
)
abstract class NeuroDatabase : RoomDatabase() {
    abstract fun neuroDao(): NeuroDao

    companion object {
        @Volatile
        private var INSTANCE: NeuroDatabase? = null

        fun getDatabase(context: Context): NeuroDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    NeuroDatabase::class.java,
                    "neuro_flex_database"
                )
                .fallbackToDestructiveMigration(dropAllTables = true)
                .build()
                INSTANCE = instance
                instance
            }
        }
    }
}

// ==========================================
// REPOSITORY PATTERN
// ==========================================

class NeuroRepository(private val dao: NeuroDao) {
    val allDailyStats: Flow<List<DailyStats>> = dao.getAllDailyStats()
    val allInterventions: Flow<List<Intervention>> = dao.getAllInterventions()
    val allReactionTimes: Flow<List<ReactionTime>> = dao.getAllReactionTimes()
    val allChallenges: Flow<List<Challenge>> = dao.getAllChallenges()
    val userSettings: Flow<UserSettings?> = dao.getUserSettingsFlow()

    suspend fun getDailyStatsForDate(date: String): DailyStats {
        return dao.getDailyStatsForDate(date) ?: DailyStats(date)
    }

    suspend fun insertDailyStats(stats: DailyStats) {
        dao.insertDailyStats(stats)
    }

    suspend fun insertIntervention(intervention: Intervention) {
        dao.insertIntervention(intervention)
    }

    suspend fun insertReactionTime(reactionTime: ReactionTime) {
        dao.insertReactionTime(reactionTime)
    }

    suspend fun insertChallenge(challenge: Challenge) {
        dao.insertChallenge(challenge)
    }

    suspend fun getUserSettings(): UserSettings {
        return dao.getUserSettings() ?: UserSettings()
    }

    suspend fun insertUserSettings(settings: UserSettings) {
        dao.insertUserSettings(settings)
    }
}

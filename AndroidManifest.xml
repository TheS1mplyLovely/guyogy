package com.example.service

import android.accessibilityservice.AccessibilityService
import android.app.*
import android.content.Context
import android.content.Intent
import android.graphics.PixelFormat
import android.os.Build
import android.os.IBinder
import android.util.Log
import android.view.Gravity
import android.view.LayoutInflater
import android.view.View
import android.view.WindowManager
import android.view.accessibility.AccessibilityEvent
import androidx.core.app.NotificationCompat
import com.example.MainActivity
import com.example.R

/**
 * Foreground Service that maintains the active tracking state and persistent notification
 * conforming to Android 14 requirements.
 */
class NeuroFlexForegroundService : Service() {

    companion object {
        private const val CHANNEL_ID = "neuroflex_monitoring_channel"
        private const val NOTIFICATION_ID = 4567

        fun start(context: Context) {
            val intent = Intent(context, NeuroFlexForegroundService::class.java)
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
                context.startForegroundService(intent)
            } else {
                context.startService(intent)
            }
        }

        fun stop(context: Context) {
            val intent = Intent(context, NeuroFlexForegroundService::class.java)
            context.stopService(intent)
        }
    }

    override fun onCreate() {
        super.onCreate()
        createNotificationChannel()
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val notification = createNotification("Active Focus Shield Enabled", "Restoring prefrontal control and tracking executive reserves.")
        
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            startForeground(
                NOTIFICATION_ID, 
                notification, 
                android.content.pm.ServiceInfo.FOREGROUND_SERVICE_TYPE_SPECIAL_USE
            )
        } else {
            startForeground(NOTIFICATION_ID, notification)
        }
        
        return START_STICKY
    }

    override fun onBind(intent: Intent?): IBinder? = null

    private fun createNotification(title: String, content: String): Notification {
        val pendingIntent = PendingIntent.getActivity(
            this,
            0,
            Intent(this, MainActivity::class.java),
            PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
        )

        return NotificationCompat.Builder(this, CHANNEL_ID)
            .setContentTitle(title)
            .setContentText(content)
            .setSmallIcon(android.R.drawable.ic_dialog_info)
            .setOngoing(true)
            .setContentIntent(pendingIntent)
            .setCategory(NotificationCompat.CATEGORY_SERVICE)
            .setPriority(NotificationCompat.PRIORITY_LOW)
            .build()
    }

    private fun createNotificationChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(
                CHANNEL_ID,
                "NeuroFlex Monitor",
                NotificationManager.IMPORTANCE_LOW
            ).apply {
                description = "Tracks continuous social usage and estimates prefrontal fatigue."
            }
            val manager = getSystemService(NotificationManager::class.java)
            manager?.createNotificationChannel(channel)
        }
    }
}

/**
 * Accessibility Service that detects when target social media apps are active on screen.
 * Respects user's privacy and uses zero network or disk logging of content.
 */
class NeuroFlexAccessibilityService : AccessibilityService() {

    private val monitoredPackages = setOf(
        "com.instagram.android",      // Instagram
        "com.zhiliaoapp.musically",   // TikTok
        "com.google.android.youtube",  // YouTube Shorts
        "com.twitter.android",        // X / Twitter
        "com.facebook.katana",        // Facebook
        "com.facebook.orca",          // Messenger
        "com.snapchat.android"        // Snapchat
    )

    private var currentActivePackage: String? = null
    private var sessionStartTime: Long = 0

    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
        if (event?.eventType == AccessibilityEvent.TYPE_WINDOW_STATE_CHANGED) {
            val packageName = event.packageName?.toString() ?: return
            
            if (packageName != currentActivePackage) {
                handleAppTransition(currentActivePackage, packageName)
                currentActivePackage = packageName
            }
        }
    }

    private fun handleAppTransition(oldPackage: String?, newPackage: String?) {
        val now = System.currentTimeMillis()
        if (oldPackage != null && monitoredPackages.contains(oldPackage)) {
            val durationMs = now - sessionStartTime
            Log.d("NeuroFlexAccessibility", "Finished session of $oldPackage. Duration: ${durationMs / 1000}s")
            // Send broadcast to update local state in app
            val intent = Intent("com.example.neuroflex.SESSION_UPDATE").apply {
                putExtra("package_name", oldPackage)
                putExtra("duration_ms", durationMs)
                setPackage(packageName)
            }
            sendBroadcast(intent)
        }

        if (newPackage != null && monitoredPackages.contains(newPackage)) {
            sessionStartTime = now
            Log.d("NeuroFlexAccessibility", "Started session of $newPackage")
            val intent = Intent("com.example.neuroflex.SESSION_STARTED").apply {
                putExtra("package_name", newPackage)
                setPackage(packageName)
            }
            sendBroadcast(intent)
        }
    }

    override fun onInterrupt() {
        Log.d("NeuroFlexAccessibility", "Accessibility Service Interrupted")
    }

    override fun onServiceConnected() {
        super.onServiceConnected()
        Log.d("NeuroFlexAccessibility", "Accessibility Service Successfully Connected")
    }
}

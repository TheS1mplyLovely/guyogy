package com.example.data.api

import com.example.BuildConfig
import com.squareup.moshi.JsonClass
import okhttp3.OkHttpClient
import retrofit2.Retrofit
import retrofit2.converter.moshi.MoshiConverterFactory
import retrofit2.http.Body
import retrofit2.http.POST
import retrofit2.http.Query
import java.util.concurrent.TimeUnit

@JsonClass(generateAdapter = true)
data class Part(val text: String?)

@JsonClass(generateAdapter = true)
data class Content(val parts: List<Part>)

@JsonClass(generateAdapter = true)
data class GenerateContentRequest(
    val contents: List<Content>,
    val systemInstruction: Content? = null
)

@JsonClass(generateAdapter = true)
data class Candidate(val content: Content)

@JsonClass(generateAdapter = true)
data class GenerateContentResponse(val candidates: List<Candidate>?)

interface GeminiApiService {
    @POST("v1beta/models/gemini-3.5-flash:generateContent")
    suspend fun generateContent(
        @Query("key") apiKey: String,
        @Body request: GenerateContentRequest
    ): GenerateContentResponse
}

object GeminiClient {
    private val okHttpClient = OkHttpClient.Builder()
        .connectTimeout(60, TimeUnit.SECONDS)
        .readTimeout(60, TimeUnit.SECONDS)
        .writeTimeout(60, TimeUnit.SECONDS)
        .build()

    private val retrofit = Retrofit.Builder()
        .baseUrl("https://generativelanguage.googleapis.com/")
        .client(okHttpClient)
        .addConverterFactory(MoshiConverterFactory.create())
        .build()

    val service: GeminiApiService = retrofit.create(GeminiApiService::class.java)

    /**
     * Helper function to call the Gemini API safely with error handling.
     */
    suspend fun generateNeuroInsights(
        todayScreenTimeMinutes: Int,
        mentalRecoveryScore: Int,
        cognitiveFlexibilityScore: Int,
        stroopAvgReactionTimeMs: Long,
        recentInterventionsCount: Int
    ): String {
        val apiKey = BuildConfig.GEMINI_API_KEY
        if (apiKey.isEmpty() || apiKey == "MY_GEMINI_API_KEY") {
            return "Gemini bağlantısı çevrimdışı. Gerçek zamanlı Yapay Zeka Bilişsel Koçunuzu etkinleştirmek için Sırlar panelinde geçerli bir GEMINI_API_KEY girin."
        }

        val prompt = """
            Kullanıcının günlük özeti için kişiselleştirilmiş, son derece ilham verici, nörobilim tabanlı psikolojik bir ipucu oluşturun.
            Bugünün İstatistikleri:
            - Takip Edilen Sosyal Medya Ekran Süresi: $todayScreenTimeMinutes dakika
            - Prefrontal Yönetici İyileşme Skoru: $mentalRecoveryScore%
            - Bilişsel Esneklik (Stroop Performansı): $cognitiveFlexibilityScore%
            - Ortalama Stroop Renk-Kelime Reaksiyon Hızı: $stroopAvgReactionTimeMs ms
            - Başarıyla Gerçekleştirilen Müdahaleler: $recentInterventionsCount kez

            Kurallar:
            1. Google Pixel AI Koçu gibi son derece ilgi çekici, yetkin ama şefkatli bir dil kullanın.
            2. 'Dopamin aşağı regülasyonu' (dopamine down-regulation), 'amigdala kaçırılması' (amygdala hijack), 'prefrontal korteks reaktivasyonu', 'yönetici yorgunluğu' (executive fatigue) veya 'nöroplastik yeniden kablolama' (neuroplastic re-wiring) gibi kavramlara atıfta bulunun.
            3. 1 adet son derece kısa ve uygulanabilir nörobilimsel mikro alışkanlık önerin (örn. 'Parasempatik sistemi devreye sokmak için 20 saniye boyunca uzak bir noktaya bakın' veya '5 döngü fizyolojik iç çekme yapın').
            4. 4 cümleyi geçmeyin. Etkileyici ve görsel bir anlatım sunun.
            5. Cevabınız tamamen Türkçe olmalıdır.
        """.trimIndent()

        val requestBody = GenerateContentRequest(
            contents = listOf(Content(parts = listOf(Part(text = prompt)))),
            systemInstruction = Content(
                parts = listOf(Part(text = "Sen DeepMind'da eğitim almış, Klinik Psikoloji ve Bilişsel Nörobilim alanında uzman bir NeuroFlex Yapay Zeka Koçusun. Amacın, prefrontal özdenetim tekniklerini öğreterek kullanıcıların sosyal medya dürtüsel döngülerini engellemeden kırmalarına rehberlik etmektir. Cevaplarını her zaman Türkçe yaz."))
            )
        )

        return try {
            val response = service.generateContent(apiKey, requestBody)
            val result = response.candidates?.firstOrNull()?.content?.parts?.firstOrNull()?.text
            result ?: "Prefrontal rezervinizi geri kazanmaya odaklanın. Görsel dopamin yollarını sıfırlamak için 20 saniye boyunca uzak bir ufka bakın."
        } catch (e: Exception) {
            "Nörobilimsel Bilgi: Aşırı hızlı görev geçişi prefrontal oksijenlenmeyi tüketir. Şimdi 3 derin nefesle sıfırlayın. (Gemini bağlantı hatası: ${e.localizedMessage})"
        }
    }
}

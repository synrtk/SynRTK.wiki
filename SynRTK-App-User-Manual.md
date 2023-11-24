# SynRTK App User Manual



# Android Kotlin Example Code

``` kotlin
package com.synerex.samplebroadcastreceiver

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.IntentFilter
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.widget.TextView
import android.widget.Toast
import java.text.DecimalFormat

class MainActivity : AppCompatActivity() {

    private var text_usb_conn:TextView?=null
    private var text_ntrip_conn:TextView?=null
    private var text_data:TextView?=null
    private var text_nmea:TextView?=null

    private val broad = object:BroadcastReceiver() {
        override fun onReceive(context: Context?, intent: Intent?) {
            when(intent?.action) {
                "com.synerex.syn_rtk.connection" -> {
                    val usbConnected = intent.getBooleanExtra("usbConnected", false)
                    text_usb_conn?.text =
                        "USB: ${if (usbConnected) "Connected" else "Disconnected"}"

                    val ntripConnected = intent.getBooleanExtra("ntripConnected", false)
                    text_ntrip_conn?.text =
                        "NTRIP: ${if (ntripConnected) "Connected" else "Disconnected"}"
                }
                "com.synerex.syn_rtk.position" -> {
                    val UTC = intent.getStringExtra("UTC")
                    val Latitude = intent.getStringExtra("Latitude")
                    val Longitude = intent.getStringExtra("Longitude")
                    val FixMode = intent.getStringExtra("FixMode")
                    val SatellitesUsed = intent.getIntExtra("SatellitesUsed", 0)
                    val AltitudeMsl = intent.getDoubleExtra("AltitudeMsl", 0.0)
                    val GeoidSeperation = intent.getDoubleExtra("GeoidSeperation", 0.0)
                    val AgeOfDifferentialCorrections = intent.getDoubleExtra("AgeOfDifferentialCorrections", 0.0)
                    val PDOP = intent.getDoubleExtra("PDOP", 0.0)
                    val HDOP = intent.getDoubleExtra("HDOP", 0.0)
                    val VDOP = intent.getDoubleExtra("VDOP", 0.0)
                    val SpeedOverGround = intent.getDoubleExtra("SpeedOverGround", 0.0)

                    //Toast.makeText(context, "Receiver app receive $string", Toast.LENGTH_LONG).show()
                    text_data?.text = "UTC: $UTC\n" +
                            "Latitude: $Latitude\n" +
                            "Longitude: $Longitude\n" +
                            "FixMode: $FixMode\n" +
                            "SatellitesUsed: $SatellitesUsed\n" +
                            "AltitudeMsl: $AltitudeMsl\n" +
                            "GeoidSeperation: $GeoidSeperation\n" +
                            "AgeOfDifferentialCorrections: $AgeOfDifferentialCorrections\n" +
                            "PDOP: $PDOP\n" +
                            "HDOP: $HDOP\n" +
                            "VDOP: $VDOP\n" +
                            "SpeedOverGround: $SpeedOverGround\n";
                }
                "com.synerex.syn_rtk.nmea" -> {
                    val nmea = intent.getStringExtra("nmea")
                    text_nmea?.text = nmea;
                }
            }
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        text_usb_conn = findViewById(R.id.text_usb_conn)
        text_ntrip_conn = findViewById(R.id.text_ntrip_conn)
        text_data = findViewById(R.id.text_data)
        text_nmea = findViewById(R.id.text_nmea)

        val intentFilterConn = IntentFilter("com.synerex.syn_rtk.connection")
        registerReceiver(broad, intentFilterConn)

        val intentFilterPos = IntentFilter("com.synerex.syn_rtk.position")
        registerReceiver(broad, intentFilterPos)

        val intentFilterNmea = IntentFilter("com.synerex.syn_rtk.nmea")
        registerReceiver(broad, intentFilterNmea)
    }

    override fun onDestroy() {
        super.onDestroy()
        unregisterReceiver(broad)
    }
}
```
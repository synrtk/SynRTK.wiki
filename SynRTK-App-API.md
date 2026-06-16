**1. Transmit three types of data: Status / Position / NMEA via broadcast**

**2. Control connection by receiving control data as broadcast**

# 1. Status: "com.synerex.syn_rtk.status"
**1. When connecting a device via USB or Bluetooth, it periodically broadcasts the connection status, such as USBConnected.**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| USBConnected | boolean | USB Connected |
| BluetoothConnected | boolean | Bluetooth Connected |
| NTRIPConnected | boolean | NTRIP Connected |

**2. When control data IsRunning is received as a broadcast, Running data is transmitted once as a broadcast in response.**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| Running | boolean| true always |

# 2. Position: "com.synerex.syn_rtk.position"
**Broadcasts location information periodically**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| UTC | String | Universal time coordinated |
| Latitude | string | Latitude |
| Longitude | string | Longitude |
| FixMode | string | No Fix, 3D (3DFix), DGNSS, Fixed (RTK Fixed), Float (RTK Float) |
| SatellitesUsed | int | Number of Satellites used for Navigation |
| SatellitesInView | int | Number of Satellites in view |
| AltitudeMsl | double | Altitude (above mean sea level) |
| GeoidSeperation | double | Geoid Seperation = HAE(Height Above Ellipsoid) - MSL(Mean Sea Level) |
| AgeOfDifferentialCorrections | double | Age of Differential Corrections |
| PDOP | double | Positional Dilution of Precision |
| HDOP | double | Horizontal Dilution of Precision |
| VDOP | double | Vertical Dilution of Precision |
| SpeedOverGround | double | speed over ground |
| HRMS| string | the horizontal accuracy of current point |
| VRMS| string | the vertical accuracy of current point |
| Z | string | Elevation obtained using the KNGeoid18 model (KNGeoid18 모델을 이용하여 구한 표고) |
| X_mid | string | TM-Central Origin Coordinate X (TM-중부원점 좌표 X) |
| Y_mid | string | TM-Central Origin Coordinate Y (TM-중부원점 좌표 Y) |
| X_west | string | TM-Western Origin Coordinate X (TM-서부원점 좌표 X) |
| Y_west | string | TM-Western Origin Coordinate Y (TM-서부원점 좌표 Y) |
| X_east | string | TM-Eastern origin coordinate X (TM-동부원점 좌표 X) |
| Y_east | string | TM-Eastern origin coordinate Y (TM-동부원점 좌표 Y) |
| X_east_sea | string | TM-East Sea Origin Coordinates X (TM-동해원점 좌표 X) |
| Y_east_sea | string | TM-East Sea Origin Coordinates Y (TM-동해원점 좌표 Y) |
| X_utmk | string | UTM-K coordinate X (UTM-K 좌표 X) |
| Y_utmk | string | UTM-K coordinate Y (UTM-K 좌표 Y) |


# 3. NMEA: "com.synerex.syn_rtk.nmea"
**Broadcasts NMEA data periodically**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| NMEA | string | NMEA (The National Marine Electronics Association) Message |

# 4. Control: "com.synerex.syn_rtk.control"
**Requests are made using broadcast from apps that use the SynRTK app.**

**1. IsRunning**

***Request***
| Parameter | Type | Description |
| :-- | :-- | :-- |
| IsRunning | string| Ask if SynRTK App is running with empty string |

***Response***
| Parameter | Type | Description |
| :-- | :-- | :-- |
| Running | boolean| true always |

**2. ConnectToUSBAndNTRIP**
| Parameter | Type | Description |
| :-- | :-- | :-- |
| ConnectToUSBAndNTRIP| boolean | If true, connect to USB and NTRIP Server, if false, disconnect. |

**3. ConnectWhenUSBPluggedInOptionOn**
| Parameter | Type | Description |
| :-- | :-- | :-- |
| ConnectWhenUSBPluggedInOptionOn| boolean | Set the "Connect at plugging USB In" option as true or false |

# Example Code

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
                "com.synerex.syn_rtk.status" -> {
                    val usbConnected = intent.getBooleanExtra("USBConnected", false)
                    text_usb_conn?.text =
                        "USB: ${if (usbConnected) "Connected" else "Disconnected"}"

                    val ntripConnected = intent.getBooleanExtra("NTRIPConnected", false)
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
                    val HRMS = intent.getStringExtra("HRMS")
                    val VRMS = intent.getStringExtra("VRMS")
                    val Z = intent.getStringExtra("Z")
                    val X_mid = intent.getStringExtra("X_mid")
                    val Y_mid = intent.getStringExtra("Y_mid")
                    val X_west = intent.getStringExtra("X_west")
                    val Y_west = intent.getStringExtra("Y_west")
                    val X_east = intent.getStringExtra("X_east")
                    val Y_east = intent.getStringExtra("Y_east")
                    val X_east_sea = intent.getStringExtra("X_east_sea")
                    val Y_east_sea = intent.getStringExtra("Y_east_sea")
                    val X_utmk = intent.getStringExtra("X_utmk")
                    val X_utmk = intent.getStringExtra("X_utmk")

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
                    val nmea = intent.getStringExtra("NMEA")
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

        val intentFilterConn = IntentFilter("com.synerex.syn_rtk.status")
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
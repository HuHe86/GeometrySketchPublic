
# Live-Zusammenarbeit in GeometrySketch

*Stand: 22.12.2026*

Mit der Live-Zusammenarbeit können mehrere Personen ein Dokument gemeinsam
ansehen und bearbeiten. Ein Gerät startet die Sitzung als **Host**. Alle
Teilnehmenden sehen Änderungen; bearbeiten kann immer nur eine Person.
Der Host entscheidet, wer beitreten und wer bearbeiten darf.

## Das brauchst du

- GeometrySketch auf allen Geräten, möglichst in derselben aktuellen Version.
- Ein lokales Netzwerk, in dem sich die Geräte gegenseitig erreichen können.
- Die Anzahl der Teilnehmenden, die zuverlässig mitarbeiten können, hängt von
  der Leistung der Geräte und des Netzwerks ab.
- Die Berechtigung für den Zugriff auf das lokale Netzwerk bzw. eine
  Firewall-Freigabe, wenn das Betriebssystem danach fragt.

Es wird kein Benutzerkonto oder Cloud-Dienst benötigt.

Die Live-Zusammenarbeit ist eine Pro-Funktion und auch mit einer gültigen
Schullizenz verfügbar. Der Button ist standardmäßig oben rechts in der
Menüleiste angeheftet; seine Position lässt sich im Layout-Editor ändern.

## Sitzung starten und beitreten

1. Öffne das Dokument und starte in GeometrySketch eine Zusammenarbeit.
   Wähle aus, welche Seiten oder Ordner du freigeben möchtest.
2. Teile den angezeigten Einladungscode und die Adresse oder den QR-Code mit
   den gewünschten Personen. Der Code läuft nach zehn Minuten ab.
3. Die Teilnehmenden wählen **Sitzung beitreten**. Sie können eine gefundene
   Sitzung auswählen, die Adresse und den Code eingeben oder den QR-Code
   scannen (Android und iOS).
4. Wähle als teilnehmende Person, wo das Dokument gespeichert bzw. in welches
   vorhandene Dokument es integriert werden soll.
5. Der Host bestätigt die Anfrage, sofern er nicht die automatische Freigabe
   aktiviert hat. Anschließend kann er das Bearbeitungsrecht vergeben.

Über die Zusammenarbeitsleiste kannst du den Status sehen und dich beim Host
melden. Der Host kann das Bearbeitungsrecht zurücknehmen oder die Sitzung
beenden. Auf Smartphones und Tablets sollte GeometrySketch beim Host im
Vordergrund bleiben.

## Wenn keine Verbindung zustande kommt

1. Prüfe, ob die Sitzung läuft und ob Adresse, angezeigter Port und
   Einladungscode stimmen. Probiere gegebenenfalls einen neuen Code.
2. Prüfe, ob die Geräte im selben Netzwerk sind und GeometrySketch Zugriff
   auf das lokale Netzwerk bzw. die Firewall hat.
3. Wird die Sitzung nicht automatisch gefunden, verwende den QR-Code oder gib
   die Adresse und den Code manuell ein.
4. Gäste- und Schul-WLANs verhindern durch **Client-Isolation** manchmal
   Verbindungen zwischen Geräten. Eine manuelle Adresse oder ein QR-Code
   umgeht diese Sperre nicht. Bitte die Netzwerkverwaltung, die Kommunikation
   zum Host zu erlauben und das Host-Gerät gegebenenfalls von der
   Client-Isolation auszunehmen, oder verwende ein geeignetes anderes WLAN.
   Der Zugriff auf den beim Host angezeigten TCP-Port muss erlaubt sein.
5. Ein VPN ist nur eine Möglichkeit, wenn es die Geräte miteinander verbindet
   und der Host-Port erreichbar ist. Die automatische Suche funktioniert über
   ein VPN möglicherweise nicht; dann die VPN-Adresse und den angezeigten Port
   des Hosts manuell eingeben.

## Für Administratorinnen und Administratoren

- **Sitzungsverbindung:** Jedes teilnehmende Gerät baut eine TCP-Verbindung zum
  Host auf. Der Host verwendet bevorzugt Port **47820**. Ist dieser belegt,
  wählt die App einen anderen freien Port; maßgeblich ist der beim Host
  angezeigte Port. Der Rückverkehr auf bestehenden Verbindungen muss erlaubt
  sein. Direkte Verbindungen zwischen den teilnehmenden Geräten sind für die
  Sitzung nicht erforderlich.
- **Client-Isolation und Firewall:** Falls unterstützt, eine gezielte
  Ausnahme für die Verbindung der teilnehmenden Geräte zum Host einrichten.
  Je nach Access Point muss das Host-Gerät zusätzlich von der Client-Isolation
  ausgenommen werden. Auch die Firewall auf dem Host muss eingehende
  Verbindungen auf dem angezeigten Port erlauben. Freigaben möglichst auf die
  benötigten Geräte und Netze beschränken: Der Host lauscht auf allen
  IPv4-Schnittstellen.
  Eine Firewall-Regel allein genügt nicht, wenn der Access Point die
  Verbindung weiterhin durch Client-Isolation blockiert.
- **Automatische Suche (optional):** mDNS/Bonjour verwendet UDP-Port **5353**
  und den Diensttyp `_gsketch._tcp`. Multicast muss im betreffenden Netzwerk
  funktionieren; über Subnetzgrenzen hinweg ist die Suche nicht automatisch
  verfügbar. Ohne Suche ist der Beitritt per QR-Code oder manueller
  Host-Adresse und Port möglich, sofern die TCP-Verbindung erlaubt ist.
- **Verbindung prüfen:** Bei laufender Sitzung kann auf einem Windows-Client
  beispielsweise `Test-NetConnection -ComputerName 192.168.0.10 -Port 47820`
  ausgeführt werden. IP-Adresse und Port durch die beim Host angezeigten
  Werte ersetzen. `TcpTestSucceeded: True` bestätigt nur die TCP-Erreichbarkeit,
  nicht die automatische Suche oder einen erfolgreichen Sitzungsbeitritt.

## Was wird geteilt?

Der Host legt fest, welche Seiten und Ordner geteilt werden. Nicht
freigegebene Seiten bleiben privat. Die Teilnehmenden erhalten eine lokale
Kopie der freigegebenen Inhalte bzw. integrieren diese in ein vorhandenes
Dokument. Einladungs- und QR-Codes solltest du nur an Personen weitergeben,
die beitreten dürfen.

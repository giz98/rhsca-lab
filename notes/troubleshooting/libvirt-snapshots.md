# Libvirt / QEMU Snapshot Troubleshooting Guide

## RHCSA Lab – Debian Host (libvirt/KVM)

---

# 1. Snapshot-Strategie für das RHCSA-Lab

## Empfohlener Workflow

### Baseline

* VM frisch installiert
* Hostname gesetzt
* Netzwerk geprüft
* Snapshot erstellen (VM ausgeschaltet)

Name:

```
baseline-clean
```

---

### Working Snapshot

Vor größeren Übungen:

1. VM herunterfahren
2. Snapshot erstellen
3. Übung durchführen

---

### Cleanup

Nach abgeschlossener Übung:

* Entweder zurücksetzen auf Baseline
* Oder Snapshot committen und neuen Baseline-Stand erzeugen

---

# 2. Wichtige Grundlagen

## Externer Snapshot (qcow2 Overlay)

Struktur:

```
base.qcow2
└── overlay.qcow2
```

Overlay enthält nur Änderungen.
Base bleibt unverändert.

Prüfen mit:

```bash
sudo qemu-img info /var/lib/libvirt/images/rhel10.1.qcow2
```

Wenn vorhanden:

```
backing file:
```

---

# 3. Typische Fehlerbilder & Lösungen

---

## Fehler 1

### "Could not open qcow2: Permission denied"

### Ursachen:

* AppArmor blockiert Zugriff
* Overlay gehört falschem User
* libvirt block-commit schlägt fehl

### Prüfen:

```bash
sudo ls -l /var/lib/libvirt/images/
sudo aa-status
sudo lsof /var/lib/libvirt/images/rhel10.1.qcow2
```

### Fix (Dateirechte):

```bash
sudo chown libvirt-qemu:libvirt-qemu overlay-file
sudo chmod 600 overlay-file
```

---

## Fehler 2

### Snapshot lässt sich nicht löschen (block-commit Problem)

### Saubere Offline-Reparatur

1. VM muss aus sein:

```bash
sudo virsh -c qemu:///system list --all
```

2. Overlay manuell committen:

```bash
sudo qemu-img commit overlay.qcow2
```

3. Overlay löschen:

```bash
sudo rm overlay.qcow2
```

4. libvirt neu starten:

```bash
sudo systemctl restart libvirtd
```

---

## Fehler 3

### VM zeigt noch auf Overlay-Datei

Prüfen:

```bash
sudo virsh -c qemu:///system domblklist rhel10.1 --details
```

Wenn dort steht:

```
/var/lib/libvirt/images/rhel10.1.1775049249
```

XML reparieren:

```bash
sudo virsh -c qemu:///system edit rhel10.1
```

Ändern von:

```xml
<source file='/var/lib/libvirt/images/overlay.qcow2'/>
```

zu:

```xml
<source file='/var/lib/libvirt/images/rhel10.1.qcow2'/>
```

---

## Fehler 4

### Snapshot existiert in virt-manager, aber Overlay ist gelöscht

Nur Metadaten entfernen:

```bash
sudo virsh -c qemu:///system snapshot-delete \
  --domain rhel10.1 \
  --snapshotname SNAPSHOTNAME \
  --metadata
```

---

# 4. Verifikation nach Reparatur

### Prüfen, ob Backing-Chain existiert

```bash
sudo qemu-img info /var/lib/libvirt/images/rhel10.1.qcow2
```

Es darf kein `backing file:` erscheinen.

---

### Prüfen, welche Datei die VM nutzt

```bash
sudo virsh -c qemu:///system domblklist rhel10.1 --details
```

Es muss stehen:

```
rhel10.1.qcow2
```

---

# 5. Best Practice für stabile Lab-Umgebung

## Regeln

* VM immer ausgeschaltet snapshotten
* virt-manager niemals mit sudo starten
* Keine Snapshot-Ketten stapeln
* Regelmäßig prüfen mit:

```bash
qemu-img info
virsh snapshot-list
```

---

## Alternative: Klonen statt Snapshots

Für komplexe Übungen:

```
virt-manager → Rechtsklick → Clone
```

Das ist stabiler als mehrere Snapshot-Ebenen.

---

# 6. Recovery Playbook (Kurzfassung)

Wenn Snapshot kaputt:

1. VM ausschalten
2. `qemu-img info` prüfen
3. Overlay committen
4. Overlay löschen
5. Domain-XML prüfen
6. Snapshot-Metadaten ggf. löschen

---

# 7. Wichtiges Wissen

libvirt speichert Snapshots auf zwei Ebenen:

1. Disk-Ebene (qcow2 Backing Chain)
2. Metadaten-Ebene (Domain XML)

Beide müssen konsistent sein.

---

Ende der Dokumentation.

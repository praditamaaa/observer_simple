error id: file:///D:/Kuliah%20POLBAN/SEMESTER%204/Analisis%20Dan%20Perancangan%20Perangkat%20Lunak%201/Praktikum/W12/Main.java:java/util/ArrayList#
file:///D:/Kuliah%20POLBAN/SEMESTER%204/Analisis%20Dan%20Perancangan%20Perangkat%20Lunak%201/Praktikum/W12/Main.java
empty definition using pc, found symbol in pc: java/util/ArrayList#
empty definition using semanticdb
empty definition using fallback
non-local guesses:

offset: 17
uri: file:///D:/Kuliah%20POLBAN/SEMESTER%204/Analisis%20Dan%20Perancangan%20Perangkat%20Lunak%201/Praktikum/W12/Main.java
text:
```scala
import java.util.@@ArrayList;
import java.util.List;

// ==========================================
// 1. PENDUKUNG (DOMAIN MODELS)
// ==========================================
enum StatusReservasi {
    PENDING, CONFIRMED, CANCELLED
}

class Mahasiswa {
    private String nama;
    private String email;

    public Mahasiswa(String nama, String email) {
        this.nama = nama;
        this.email = email;
    }
    public String getNama() { return nama; }
    public String getEmail() { return email; }
}

class Reservasi {
    private String id;
    private Mahasiswa mahasiswa;
    private String ruangan;
    private StatusReservasi status;

    public Reservasi(String id, Mahasiswa m, String ruangan) {
        this.id = id;
        this.mahasiswa = m;
        this.ruangan = ruangan;
        this.status = StatusReservasi.PENDING;
    }

    public void setStatus(StatusReservasi status) { this.status = status; }
    public StatusReservasi getStatus() { return status; }
    public Mahasiswa getMahasiswa() { return mahasiswa; }
    public String getRuangan() { return ruangan; }
    public String getId() { return id; }
}

// ==========================================
// 2. SINGLETON PATTERN 
// ==========================================
class DatabaseConnectionManager {
    private static DatabaseConnectionManager instance;
    private String connectionString;

    private DatabaseConnectionManager() {
        // Simulasi inisialisasi koneksi
        this.connectionString = "jdbc:postgresql://localhost:5432/db_polban_ruangan";
        System.out.println("[SINGLETON] Membuka koneksi database baru...");
    }

    public static synchronized DatabaseConnectionManager getInstance() {
        if (instance == null) {
            instance = new DatabaseConnectionManager();
        }
        return instance;
    }

    public void executeQuery(String query) {
        System.out.println("[DB-QUERY] Menjalankan: " + query);
    }
}

// ==========================================
// 3. OBSERVER PATTERN 
// ==========================================
interface NotificationObserver {
    void onReservasiUpdated(Reservasi reservasi);
}

class EmailNotificationObserver implements NotificationObserver {
    @Override
    public void onReservasiUpdated(Reservasi r) {
        System.out.println("[NOTIF-EMAIL] Mengirim email ke " + r.getMahasiswa().getEmail());
        System.out.println(" > Pesan: Halo " + r.getMahasiswa().getNama() + 
                           ", Reservasi " + r.getRuangan() + " Anda telah " + r.getStatus());
    }
}

class PushNotificationObserver implements NotificationObserver {
    @Override
    public void onReservasiUpdated(Reservasi r) {
        System.out.println("[NOTIF-PUSH] Notifikasi Aplikasi: Reservasi " + r.getId() + " BERHASIL!");
    }
}

class ReservasiService {
    private List<NotificationObserver> observers = new ArrayList<>();

    public void addObserver(NotificationObserver o) { observers.add(o); }

    public void konfirmasiReservasi(Reservasi r) {
        System.out.println("\n[SYSTEM] Mengkonfirmasi reservasi ID: " + r.getId() + "...");
        r.setStatus(StatusReservasi.CONFIRMED);
        
        // Simpan ke database menggunakan Singleton
        DatabaseConnectionManager.getInstance().executeQuery(
            "UPDATE reservasi SET status='CONFIRMED' WHERE id='" + r.getId() + "'"
        );

        notifyAllObservers(r);
    }

    private void notifyAllObservers(Reservasi r) {
        for (NotificationObserver o : observers) {
            o.onReservasiUpdated(r);
        }
    }
}

// ==========================================
// 4. MAIN CLASS UNTUK DEMO
// ==========================================
public class Main {
    public static void main(String[] args) {
        System.out.println("=== DEMO DESIGN PATTERN: SISTEM PEMINJAMAN RUANGAN ===\n");

        // 1. Demo Singleton: Mencoba ambil instance DB berkali-kali
        System.out.println("--- Tahap 1: Inisialisasi Database (Singleton) ---");
        DatabaseConnectionManager db1 = DatabaseConnectionManager.getInstance();
        DatabaseConnectionManager db2 = DatabaseConnectionManager.getInstance();
        System.out.println("Apakah instance db1 dan db2 sama? " + (db1 == db2));

        // 2. Setup Data
        Mahasiswa mhs = new Mahasiswa("Praditama", "praditama@polban.ac.id");
        Reservasi res = new Reservasi("RSV-001", mhs, "Gedung JTK-201");

        // 3. Setup Observer
        ReservasiService service = new ReservasiService();
        service.addObserver(new EmailNotificationObserver());
        service.addObserver(new PushNotificationObserver());

        // 4. Jalankan Aksi (Trigger Observer & Singleton)
        System.out.println("\n--- Tahap 2: Proses Konfirmasi (Observer) ---");
        service.konfirmasiReservasi(res);

        System.out.println("\n=== DEMO SELESAI ===");
    }
}
```


#### Short summary: 

empty definition using pc, found symbol in pc: java/util/ArrayList#
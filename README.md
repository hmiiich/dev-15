# dev-15

Rapport – LAB 15 : SQLite (Gestion des étudiants)
Objectifs d’apprentissage
Objectif	Description
Modèle métier	Créer une classe Etudiant
Accès aux données	Utiliser SQLiteOpenHelper
CRUD	Implémenter Create, Read, Update, Delete
Test	Vérifier via Logcat
UI	Ajouter interface simple (ajout, recherche, suppression)
Architecture cible
text
Application Android
├── classes/Etudiant.java (modèle)
├── util/MySQLiteHelper.java (SQLiteOpenHelper)
├── service/EtudiantService.java (CRUD)
└── MainActivity.java (UI + événements)
Tâche 1 – Modèle Etudiant
java
public class Etudiant {
    private int id;
    private String nom;
    private String prenom;

    // constructeurs, getters, setters
}
Tâche 2 – SQLiteOpenHelper + Service CRUD
2.1 – MySQLiteHelper
java
public class MySQLiteHelper extends SQLiteOpenHelper {
    private static final String DATABASE_NAME = "ecole";
    private static final int DATABASE_VERSION = 1;

    private static final String CREATE_TABLE_ETUDIANT =
        "CREATE TABLE etudiant (" +
        "id INTEGER PRIMARY KEY AUTOINCREMENT," +
        "nom TEXT," +
        "prenom TEXT)";

    public MySQLiteHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(CREATE_TABLE_ETUDIANT);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS etudiant");
        onCreate(db);
    }
}
2.2 – EtudiantService (CRUD complet)
Méthode	Rôle	SQL correspondant
create(Etudiant e)	Ajouter un étudiant	INSERT
update(Etudiant e)	Modifier	UPDATE
findById(int id)	Chercher par ID	SELECT ... WHERE id=?
delete(Etudiant e)	Supprimer	DELETE
findAll()	Lister tous	SELECT *
Extrait clé – create :

java
public void create(Etudiant e) {
    SQLiteDatabase db = helper.getWritableDatabase();
    ContentValues values = new ContentValues();
    values.put("nom", e.getNom());
    values.put("prenom", e.getPrenom());
    db.insert("etudiant", null, values);
    db.close();
}
Extrait clé – findAll :

java
public List<Etudiant> findAll() {
    List<Etudiant> list = new ArrayList<>();
    SQLiteDatabase db = helper.getReadableDatabase();
    Cursor c = db.rawQuery("SELECT * FROM etudiant", null);
    while (c.moveToNext()) {
        Etudiant e = new Etudiant();
        e.setId(c.getInt(0));
        e.setNom(c.getString(1));
        e.setPrenom(c.getString(2));
        list.add(e);
    }
    c.close();
    db.close();
    return list;
}
Tâche 3 – Test avec Logcat
java
// Dans MainActivity
EtudiantService service = new EtudiantService(this);

// Ajouter
Etudiant e = new Etudiant("Dupont", "Jean");
service.create(e);
Log.d("SQLite", "Ajouté : " + e.getNom());

// Lire tous
List<Etudiant> list = service.findAll();
for (Etudiant et : list) {
    Log.d("SQLite", "ID=" + et.getId() + " Nom=" + et.getNom());
}

// Supprimer
service.delete(e);
Tâche 4 – UI CRUD (layout + événements)
Layout (activity_main.xml) :

xml
<LinearLayout>
    <EditText android:id="@+id/etNom" hint="Nom" />
    <EditText android:id="@+id/etPrenom" hint="Prénom" />
    <Button android:id="@+id/btnAjouter" text="Ajouter" />
    <Button android:id="@+id/btnChercher" text="Chercher par ID" />
    <EditText android:id="@+id/etIdSupprimer" hint="ID à supprimer" />
    <Button android:id="@+id/btnSupprimer" text="Supprimer" />
    <TextView android:id="@+id/tvResultat" />
</LinearLayout>
Événements dans MainActivity :

java
btnAjouter.setOnClickListener(v -> {
    Etudiant e = new Etudiant(etNom.getText().toString(), etPrenom.getText().toString());
    service.create(e);
    tvResultat.setText("Ajouté : " + e.getNom());
});

btnChercher.setOnClickListener(v -> {
    int id = Integer.parseInt(etId.getText().toString());
    Etudiant e = service.findById(id);
    if (e != null)
        tvResultat.setText("Trouvé : " + e.getNom() + " " + e.getPrenom());
    else
        tvResultat.setText("Non trouvé");
});

btnSupprimer.setOnClickListener(v -> {
    int id = Integer.parseInt(etIdSupprimer.getText().toString());
    Etudiant e = service.findById(id);
    if (e != null) {
        service.delete(e);
        tvResultat.setText("Supprimé ID=" + id);
    }
});
Compatibilité AndroidX
Les classes utilisées (SQLiteDatabase, Cursor, ContentValues) font partie du framework Android (android.database.sqlite.*) – pas besoin de dépendance supplémentaire.

Dépannage rapide

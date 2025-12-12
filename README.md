# Nutfy

<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NUTFY Umfrage</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f9f9f9;
        }
        h1, h2 {
            color: #4a2f1b;
        }
        .section {
            background: #fff;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        label {
            display: block;
            margin: 8px 0;
        }
        input[type="text"], textarea {
            width: 100%;
            padding: 8px;
            margin-top: 5px;
            border: 1px solid #ccc;
            border-radius: 4px;
        }
        button {
            background-color: #4a2f1b;
            color: #fff;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background-color: #6b4a2f;
        }
    </style>
</head>
<body>
    <h1>NUTFY Umfrage</h1>
    <p>Wir entwickeln NUTFY, einen gesunden Snack auf Nussbasis, der Genuss, Natürlichkeit und Nachhaltigkeit verbindet. Bitte nimm dir 3–5 Minuten Zeit, um uns zu helfen, NUTFY optimal auf deine Bedürfnisse abzustimmen. Deine Antworten sind anonym.</p>

    <form id="nutfyForm">
        <!-- Abschnitt 1 -->
        <div class="section">
            <h2>Abschnitt 1: Allgemeine Angaben</h2>
            <label>Alter:</label>
            <label><input type="radio" name="alter" value="20-29"> 20–29</label>
            <label><input type="radio" name="alter" value="30-39"> 30–39</label>
            <label><input type="radio" name="alter" value="40-49"> 40–49</label>
            <label><input type="radio" name="alter" value="50+"> 50+</label>

            <label>Geschlecht:</label>
            <label><input type="radio" name="geschlecht" value="Weiblich"> Weiblich</label>
            <label><input type="radio" name="geschlecht" value="Männlich"> Männlich</label>
            <label><input type="radio" name="geschlecht" value="Divers"> Divers</label>
            <label><input type="radio" name="geschlecht" value="Keine Angabe"> Keine Angabe</label>
        </div>

        <!-- Abschnitt 2 -->
        <div class="section">
            <h2>Abschnitt 2: Snackgewohnheiten</h2>
            <label>Arbeit / Lebenssituation:</label>
            <label><input type="radio" name="arbeit" value="Student"> Student / Auszubildende*r</label>
            <label><input type="radio" name="arbeit" value="Berufstätig"> Berufstätig</label>
            <label><input type="radio" name="arbeit" value="Selbstständig"> Selbstständig / Unternehmer</label>
            <label><input type="radio" name="arbeit" value="Andere"> Andere</label>
            <input type="text" name="arbeitAndere" placeholder="Andere eingeben">

            <label>Wie oft isst du Snacks pro Woche?</label>
            <label><input type="radio" name="snacks" value="0-1"> 0–1 Mal</label>
            <label><input type="radio" name="snacks" value="2-3"> 2–3 Mal</label>
            <label><input type="radio" name="snacks" value="4-6"> 4–6 Mal</label>
            <label><input type="radio" name="snacks" value="Täglich"> Täglich</label>
        </div>

        <!-- Abschnitt 3 -->
        <div class="section">
            <h2>Abschnitt 3: NUTFY-Konzept & Präferenzen</h2>
            <label>Welche Eigenschaften sind dir wichtig?</label>
            <label><input type="checkbox" name="eigenschaften" value="Natürliche Zutaten"> Natürliche Zutaten</label>
            <label><input type="checkbox" name="eigenschaften" value="Wenig Zucker"> Wenig Zucker</label>
            <label><input type="checkbox" name="eigenschaften" value="Hoher Proteinanteil"> Hoher Proteinanteil</label>
            <label><input type="checkbox" name="eigenschaften" value="Nachhaltige Verpackung"> Nachhaltige Verpackung</label>
            <label><input type="checkbox" name="eigenschaften" value="Regional hergestellt"> Regional hergestellt</label>
            <label><input type="checkbox" name="eigenschaften" value="Innovative Geschmacksrichtungen"> Innovative Geschmacksrichtungen</label>

            <label>Wie gefällt dir der Name NUTFY?</label>
            <label><input type="radio" name="name" value="Sehr gut"> Sehr gut</label>
            <label><input type="radio" name="name" value="Gut"> Gut</label>
            <label><input type="radio" name="name" value="Neutral"> Neutral</label>
            <label><input type="radio" name="name" value="Weniger passend"> Weniger passend</label>
            <label><input type="radio" name="name" value="Gar nicht passend"> Gar nicht passend</label>
        </div>

        <!-- Freitext -->
        <div class="section">
            <h2>Abschnitt 4: Motivation & Verbesserung</h2>
            <label>Was stört dich aktuell an den meisten Snacks?</label>
            <textarea name="stoerung" rows="3"></textarea>

            <label>Was müsste NUTFY haben, damit du ihn regelmäßig kaufst?</label>
            <textarea name="nutfyKauf" rows="3"></textarea>

            <label>Weitere Ideen, Wünsche oder Feedback:</label>
            <textarea name="feedback" rows="3"></textarea>
        </div>

        <button type="submit">Absenden</button>
    </form>

    <script>
        document.getElementById('nutfyForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Vielen Dank für deine Teilnahme! (Hier könnte die Speicherung erfolgen)');
        });
    </script>
</body>
</html>

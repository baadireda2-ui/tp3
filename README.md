<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Reda BAADI CV</title>
    
    <style>
        
        body {
            font-family: Arial, sans-serif;
            background-color: #f5f5f5;
            padding: 20px;
        }

        .cv-container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            overflow: hidden;
        }

        .header {
            display: flex;
            align-items: center;
            padding: 30px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        .photo-container {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            overflow: hidden;
            border: 4px solid white;
            margin-right: 30px;
            background-color: #ddd;
        }
        .photo-placeholder {
            width: 100%;
            height: 100%;
            background-color: #ccc;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #666;
            font-size: 14px;
        }

        .personal-info {
            flex: 1;
        }

        .name {
            font-size: 2em;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .info-section {
            padding: 30px;
        }

        .section-title {
            font-size: 1.5em;
            color: #333;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #667eea;
        }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .info-item {
            margin-bottom: 15px;
        }

        .info-label {
            font-weight: bold;
            color: #667eea;
            margin-bottom: 5px;
        }

        .info-content {
            color: #333;
        }

        @media (max-width: 600px) {
            .header {
                flex-direction: column;
                text-align: center;
            }
            .photo-container {
                margin-right: 0;
                margin-bottom: 20px;
            }
            .personal-info {
                align-items: center;
            }
        }
    </style>
</head>
<body>
    <div class="cv-container">
        <div class="header">
            <div class="photo-container">
            <img src="C:\Users\BAADIREDA\Desktop\cv\Lip-Gallagher.Shameless.webp" alt="Photo de Profil" style="width:100%; height:100%; object-fit:cover;">
            </div>
            <div class="personal-info">
                <h1 class="name">Reda BAADI</h1>
                <p>Etudiant en FPO</p>
            </div>
        </div>
        <div class="info-section">
            <h2 class="section-title">Informations</h2>
            <div class="info-grid">
                <div class="info-column">
                    <div class="info-item">
                        <div class="info-label">Email</div>
                        <div class="info-content">baadireda2@gmail.com</div>
                    </div>
                    <div class="info-item">
                        <div class="info-label">Téléphone</div>
                        <div class="info-content">+212 696-297618</div>
                    </div>
                    <div class="info-item">
                        <div class="info-label">Adresse</div>
                        <div class="info-content">840 Elhay Elmohammadi,Ouarzazate</div>
                    </div>
                </div>
                
                <div class="info-column">
                    <div class="info-item">
                        <div class="info-label">LinkedIn</div>
                        <div class="info-content">www.linkedin.com/in/reda-baadi-889bb1385</div>
                    </div>
                    <div class="info-item">
                        <div class="info-label">GitHub</div>
                        <div class="info-content">https://github.com/baadireda2-ui</div>
                    </div>
                    <div class="info-item">
                        <div class="info-label">Site Web</div>
                        <div class="info-content">reda.baadi.com</div>
                    </div>
                </div>
            </div>
        </div>
        <div class="info-section">
            <h2 class="section-title">Expérience Professionnelle</h2>
            <div class="info-item">
                <div class="info-label">Poste actuel</div>
                <div class="info-content">etudian</div>
            </div>
        </div>
        <div class="info-section">
            <h2 class="section-title">Formation</h2>
            <div class="info-item">
                <div class="info-label">Diplôme</div>
                <div class="info-content">
                    baccalauréat en sciencces physiques, Lycée mohammad 6, Ouarzazate (2024)
                </div>
            </div>
        </div>
    </div>
</body>
</html>

# ato4
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Atividade PHP</title>
</head>
<body>

    <h2>1) Caixas de Texto</h2>

    <form method="post">
        <?php
        for ($i = 1; $i <= 5; $i++) {
            echo "Campo $i: <input type='text' name='campo$i'><br><br>";
        }
        ?>
        <input type="submit" value="Enviar">
    </form>

    <hr>

    <h2>2) Lista de Equipamentos de Informática</h2>

    <?php
    $equipamentos = [
        "Computador",
        "Notebook",
        "Monitor",
        "Teclado",
        "Mouse",
        "Impressora",
        "Switch",
        "Roteador"
    ];

    echo "<ul>";
    foreach ($equipamentos as $equipamento) {
        echo "<li>$equipamento</li>";
    }
    echo "</ul>";
    ?>

    <hr>

    <h2>3) Alunos e Notas</h2>

    <?php
    $alunos = [
        "Ana" => 9.0,
        "Bruno" => 8.5,
        "Carlos" => 7.0,
        "Daniela" => 9.5,
        "Eduardo" => 6.8,
        "Fernanda" => 8.9,
        "Gabriel" => 7.7
    ];

    echo "<table border='1' cellpadding='5'>";
    echo "<tr>
            <th>Aluno</th>
            <th>Nota</th>
          </tr>";

    foreach ($alunos as $nome => $nota) {
        echo "<tr>
                <td>$nome</td>
                <td>$nota</td>
              </tr>";
    }

    echo "</table>";
    ?>

</body>
</html>

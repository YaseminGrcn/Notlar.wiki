mysql_real_escape_string() -> php de kodları filtreden geçirerek  sql injection açıklarını önlemeye yardımcı olur

$username = mysql_real_escape_string($_POST['username']);
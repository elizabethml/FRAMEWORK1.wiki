# Welcome to the FRAMEWORK1 wiki!

**1.Function query($query)----->** Prepara una sentència per la seva execució i retorna una sentència.

**2.Function bind($param,$value,$type=NULL)----->**
         En aquesta funció el que fem es que depenent del tipus de valor li assignem la constant PDO
            * Si el valor es **INT** el tipus es igual a la constant **PDO::PARAM_INT;**
            * Si el valor es **NULL** la constant serà $type = **PDO::PARAM_NULL;**
            * Per últim si el valor es **STRING** la constant es **$type = PDO::PARAM_STR;**

**3.Function execute($stmt)----->**
          Executem la sentència $stmt.
                  
                    **function execute($stmt){ **
		       **$this->$stmt->execute();**
		    **}**

**4.Function resultset()----->**
          De la sentència que hem executat ($stmt) n'extreu un array de resultats.
    
                     **$this->stmt->fetchAll(PDO::FETCH_ASSOC);**

**5.Function single()----->**Retorna el valor de fileres afectades però amb una única incidència.
**6.Function rowcont()----->**Retorna el valor de fileres afectades després d'un INSERT, UPDATE o DELETE*
**7.Function lastInsertId()----->**
            Retorna l'ultim ID com a string.
               **return $this->db->lastInsertId();**

**8.Function beginTransaction()----->** Inicialitzem la transacció.
              **$this->$db->beginTransaction();**

**9.Function endTransaction()----->**Per acabar una transacció utilitizarem el codi següent:
              **$this->$db->commit();**

**10.Function cancelTransaction()----->**Revertirà tots els canvis de la base de dades i retornarà la connexió a la manera ' autocommit '.Utilitzarem el rollback() per cancelar la transacció.
              **$this->db->rollBack();**

**11.Function debugDumpParams()----->** Realitzarem un return per depurar sentències preaparades.  
                    
		       **$this->stmt->debugDumpParams(); **

			
         
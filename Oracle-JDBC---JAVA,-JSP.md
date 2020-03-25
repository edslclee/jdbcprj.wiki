Welcome to the jdbcprj wiki!
# JSP 개발 시 oracle JDBC를 사용하여 access하는 source모음
# 1. select.java
   ###   SELECT시 default coding방식
   > Statement st = conn.createStatement();<br>
   > ResultSet rs = null; <br>
   > rs = st.executeQuery(sql); <br>
   ### 자료의 sort
   > SELECT * FROM TABLE ORDER BY ID <br>
   > SELECT * FROM TABLE ORDER BY ID DESC <br>
# 2. selectby.java
   ### SELECT * WHERE ID=?로 SQL을 만들경우 사용
   > PreparedStatement st = conn.prepareStatement(sql);<br>
   > st.setInt(1, id);<br>
   > ResultSet rs = null;<br>
   > rs = st.executeQuery();<br>
# 3. insert.java
   > String sql = "INSERT INTO NOTICE VALUES(?,?,?,?,SYSDATE,0,?)";<br>
   > st.setInt(1, id); <br>
   > st.setString(2, title); <br>
   > st = conn.prepareStatement(sql);<br>
   > int r = st.executeUpdate();<br>
   > System.out.println("변경된 row : " + r);
# 4. update.java
   > String sql = "UPDATE NOTICE SET TITLE=?, CONTENT=? WHERE ID=?";<br>
   > st.setInt(1, title); <br>
   > st.setString(2, content); <br>
   > st.setInt(3, id); <br>
   > st = conn.prepareStatement(sql);<br>
   > int r = st.executeUpdate();<br>
   > System.out.println("변경된 row : " + r);
# 5. delete.java
   > String sql = "DELETE FROM NOTICE WHERE ID =?";<br>
   > st.setInt(1, title); <br>
   > st = conn.prepareStatement(sql);<br>
   > int r = st.executeUpdate();<br>
   > System.out.println("변경된 row : " + r);
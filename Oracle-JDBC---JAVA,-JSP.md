Welcome to the jdbcprj wiki!
# JSP 개발 시 oracle DB를 JDBC를 사용하여 access하는 source모음
# 1. select.java
   ###   SELECT시 default coding방식
   > Statement st = conn.createStatement();<br>
   > ResultSet rs = null; <br>
   > rs = st.executeQuery(sql); <br>
# 2. selectby.java
   ### SELECT * WHERE ID=?로 SQL을 만들경우 사용
   > PreparedStatement st = conn.prepareStatement(sql);<br>
   > st.setInt(1, id);<br>
   > ResultSet rs = null;<br>
   > rs = st.executeQuery();<br>
   
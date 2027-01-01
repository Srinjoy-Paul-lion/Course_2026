## A.1.4
```java
import java.sql.*;

class OracleConn {
  public static void main(String[] args) throws Exception {
    Class.forName("oracle.jdbc.driver.OracleDriver");
    Connection con = DriverManager.getConnection("jdbc:oracle:thin:@localhost:1521:xe", "system", "pass");
    System.out.println("Connected");
    con.close();
  }
}
```

## A.2.2
```xml
<student>
  <name>Ananya Sen</name>
  <rollNumber>101</rollNumber>
  <department>MCA</department>
</student>
```

## A.3.4
```java
import java.io.*;
import javax.servlet.http.*;

public class UserServlet extends HttpServlet {
  protected void doPost(HttpServletRequest req, HttpServletResponse res) throws IOException {
    String username = req.getParameter("username");
    res.getWriter().print("Hello " + username);
  }
}
```

## A.4.4
```jsp
<%@ page import="java.util.Date" %>
<%= new Date() %>
```

## A.5.4
```java
import java.io.Serializable;

public class StudentBean implements Serializable {
  private String studentName;

  public StudentBean() {}

  public String getStudentName() {
    return studentName;
  }

  public void setStudentName(String studentName) {
    this.studentName = studentName;
  }
}
```

## A.6.3
```jsp
${student.name}
```

## A.7.2
```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<c:forEach var="i" begin="1" end="5">
  ${i}
</c:forEach>
```

## A.7.3
```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<c:if test="${student.marks >= 40}">
  Pass
</c:if>
```

## A.8.4
```java
import javax.servlet.*;
import javax.servlet.annotation.*;

@WebFilter("/admin/*")
public class AdminFilter implements Filter {
  public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) {}
}
```

## B.1
```java
import java.sql.*;
import java.util.*;

class InsertStudent {
  public static void main(String[] args) {
    String sql = "INSERT INTO STUDENT(Roll_No, Name, Department, Marks) VALUES(?, ?, ?, ?)";
    try {
      Class.forName("oracle.jdbc.driver.OracleDriver");
      try (Scanner sc = new Scanner(System.in);
           Connection con = DriverManager.getConnection(
             "jdbc:oracle:thin:@localhost:1521:xe", "system", "password");
           PreparedStatement ps = con.prepareStatement(sql)) {
        ps.setInt(1, sc.nextInt());
        ps.setString(2, sc.next());
        ps.setString(3, sc.next());
        ps.setDouble(4, sc.nextDouble());
        System.out.println("Inserted: " + ps.executeUpdate());
      }
    } catch (SQLException e) {
      System.out.println("SQL Error: " + e.getMessage());
    } catch (Exception e) {
      System.out.println("Error: " + e.getMessage());
    }
  }
}
```

## B.3
```java
import java.sql.*;
import java.util.*;

class StudentInsert {
  public static void main(String[] args) throws Exception {
    Class.forName("com.mysql.cj.jdbc.Driver");
    try (Scanner sc = new Scanner(System.in);
         Connection con = DriverManager.getConnection(
           "jdbc:mysql://localhost:3306/college", "root", "password");
         PreparedStatement ps = con.prepareStatement(
           "INSERT INTO STUDENT(Roll_No, Name, Department, Marks) VALUES(?, ?, ?, ?)")) {
      ps.setInt(1, sc.nextInt());
      ps.setString(2, sc.next());
      ps.setString(3, sc.next());
      ps.setDouble(4, sc.nextDouble());
      System.out.println("Inserted: " + ps.executeUpdate());
    }
  }
}
```

## B.5
```java
import javax.xml.parsers.*;
import org.w3c.dom.*;

class ReadBooksDOM {
  public static void main(String[] args) throws Exception {
    Document doc = DocumentBuilderFactory.newInstance()
      .newDocumentBuilder().parse("books.xml");
    NodeList list = doc.getElementsByTagName("book");
    for (int i = 0; i < list.getLength(); i++) {
      Element b = (Element) list.item(i);
      System.out.println(
        b.getElementsByTagName("title").item(0).getTextContent() + " - " +
        b.getElementsByTagName("price").item(0).getTextContent()
      );
    }
  }
}
```

## B.6
```xml
<!-- library.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<library>
  <book>
    <bookId>B101</bookId>
    <title>Effective Java</title>
    <author>Joshua Bloch</author>
    <price>650</price>
    <publicationYear>2018</publicationYear>
  </book>
  <book>
    <bookId>B102</bookId>
    <title>Clean Code</title>
    <author>Robert Martin</author>
    <price>550</price>
    <publicationYear>2008</publicationYear>
  </book>
  <book>
    <bookId>B103</bookId>
    <title>Head First JSP</title>
    <author>Bryan Basham</author>
    <price>600</price>
    <publicationYear>2008</publicationYear>
  </book>
</library>

<!-- library.xsd -->
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="library">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="book" maxOccurs="unbounded">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="bookId" type="xs:string"/>
              <xs:element name="title" type="xs:string"/>
              <xs:element name="author" type="xs:string"/>
              <xs:element name="price">
                <xs:simpleType>
                  <xs:restriction base="xs:decimal">
                    <xs:minExclusive value="0"/>
                  </xs:restriction>
                </xs:simpleType>
              </xs:element>
              <xs:element name="publicationYear" type="xs:integer"/>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

## B.7
```java
import java.io.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebServlet("/visit")
public class VisitServlet extends HttpServlet {
  protected void doGet(HttpServletRequest req, HttpServletResponse res) throws IOException {
    HttpSession session = req.getSession(true);
    Integer count = (Integer) session.getAttribute("visitCount");
    count = (count == null) ? 1 : count + 1;
    session.setAttribute("visitCount", count);
    res.setContentType("text/html");
    res.getWriter().print("Visits: " + count);
  }
}
```

## B.9
```html
<!-- calc.html -->
<form action="CalcServlet" method="post">
  Number 1: <input type="number" name="num1" required>
  Number 2: <input type="number" name="num2" required>
  <button>Calculate</button>
</form>

// CalcServlet.java
import java.io.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebServlet("/CalcServlet")
public class CalcServlet extends HttpServlet {
  protected void doPost(HttpServletRequest req, HttpServletResponse res) throws IOException {
    double a = Double.parseDouble(req.getParameter("num1"));
    double b = Double.parseDouble(req.getParameter("num2"));
    res.setContentType("text/html");
    res.getWriter().print(
      "Sum: " + (a + b) + "<br>Difference: " + (a - b) + "<br>Product: " + (a * b)
    );
  }
}
```

## B.10
```java
// RouterServlet.java
import java.io.*;
import javax.servlet.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebServlet("/RouterServlet")
public class RouterServlet extends HttpServlet {
  protected void doPost(HttpServletRequest req, HttpServletResponse res)
      throws ServletException, IOException {
    String role = req.getParameter("role");
    String target = "admin".equals(role) ? "AdminServlet" : "UserServlet";
    req.getRequestDispatcher(target).forward(req, res);
  }
}

// AdminServlet.java
import java.io.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebServlet("/AdminServlet")
public class AdminServlet extends HttpServlet {
  protected void doPost(HttpServletRequest req, HttpServletResponse res) throws IOException {
    res.getWriter().print("Welcome Admin");
  }
}
```

## B.11
```java
// Product.java
import java.io.Serializable;

public class Product implements Serializable {
  private String productName;
  private double price;
  private int quantity;

  public Product() {}

  public String getProductName() { return productName; }
  public void setProductName(String productName) { this.productName = productName; }
  public double getPrice() { return price; }
  public void setPrice(double price) { this.price = price; }
  public int getQuantity() { return quantity; }
  public void setQuantity(int quantity) { this.quantity = quantity; }
}

<%-- product.jsp --%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<jsp:useBean id="p" class="Product"/>
<jsp:setProperty name="p" property="productName" value="Keyboard"/>
<jsp:setProperty name="p" property="price" value="2800"/>
<jsp:setProperty name="p" property="quantity" value="2"/>
<c:set var="total" value="${p.price * p.quantity}"/>
Product: <c:out value="${p.productName}"/> | Price: ${p.price} | Qty: ${p.quantity} | Total: ${total}
<c:if test="${total > 5000}">
  <br>Eligible for Discount
</c:if>
```

## B.14
```html
<!-- marks.html -->
<form action="grade.jsp" method="post">
  Subject 1: <input type="number" name="m1" required>
  Subject 2: <input type="number" name="m2" required>
  Subject 3: <input type="number" name="m3" required>
  <button>Calculate</button>
</form>

<%-- grade.jsp --%>
<%
  double m1 = Double.parseDouble(request.getParameter("m1"));
  double m2 = Double.parseDouble(request.getParameter("m2"));
  double m3 = Double.parseDouble(request.getParameter("m3"));
  double total = m1 + m2 + m3;
  double avg = total / 3.0;
  String grade = (avg >= 75) ? "A" : (avg >= 60) ? "B" : (avg >= 40) ? "C" : "Fail";
%>
Total: <%= total %> | Average: <%= avg %> | Grade: <%= grade %>
```

## B.16
```html
<!-- login.html -->
<form action="validate.jsp" method="post">
  Username: <input name="username" required>
  Password: <input type="password" name="password" required>
  <button>Login</button>
</form>

<%-- validate.jsp --%>
<%
  String u = request.getParameter("username");
  String p = request.getParameter("password");
  if ("admin".equals(u) && "1234".equals(p)) {
    out.print("Login Successful");
  } else {
    out.print("Invalid Credentials");
  }
%>
```

## B.17
```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebFilter("/protected/*")
public class AuthFilter implements Filter {
  public void init(FilterConfig config) {}

  public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
      throws IOException, ServletException {
    HttpServletRequest r = (HttpServletRequest) req;
    HttpSession s = r.getSession(false);
    if (s != null && s.getAttribute("username") != null) {
      chain.doFilter(req, res);
    } else {
      ((HttpServletResponse) res).sendRedirect(r.getContextPath() + "/login.jsp");
    }
  }

  public void destroy() {}
}
```

## B.19
```java
// Rectangle.java
import java.io.Serializable;

public class Rectangle implements Serializable {
  private double length;
  private double breadth;

  public Rectangle() {}

  public double getLength() { return length; }
  public void setLength(double length) { this.length = length; }
  public double getBreadth() { return breadth; }
  public void setBreadth(double breadth) { this.breadth = breadth; }
}

<%-- rectangle.jsp --%>
<form method="post">
  Length: <input name="length">
  Breadth: <input name="breadth">
  <button>Calculate</button>
</form>
<jsp:useBean id="r" class="Rectangle"/>
<jsp:setProperty name="r" property="*"/>
Area: ${r.length * r.breadth} | Perimeter: ${2 * (r.length + r.breadth)}
```

## B.23
```java
// Employee.java
import java.io.Serializable;

public class Employee implements Serializable {
  private int id;
  private String name;
  private double salary;

  public Employee(int id, String name, double salary) {
    this.id = id;
    this.name = name;
    this.salary = salary;
  }

  public int getId() { return id; }
  public String getName() { return name; }
  public double getSalary() { return salary; }
}

// EmployeeServlet.java
import java.io.*;
import java.util.*;
import javax.servlet.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebServlet("/employees")
public class EmployeeServlet extends HttpServlet {
  protected void doGet(HttpServletRequest req, HttpServletResponse res)
      throws ServletException, IOException {
    req.setAttribute("employees", List.of(
      new Employee(101, "Arjun", 65000),
      new Employee(102, "Sneha", 42000)
    ));
    req.getRequestDispatcher("employees.jsp").forward(req, res);
  }
}

<%-- employees.jsp --%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<table border="1">
  <tr><th>ID</th><th>Name</th><th>Salary</th></tr>
  <c:forEach var="emp" items="${employees}">
    <tr style="${emp.salary > 50000 ? 'background:yellow' : ''}">
      <td>${emp.id}</td>
      <td><c:out value="${emp.name}"/></td>
      <td>${emp.salary}</td>
    </tr>
  </c:forEach>
</table>
```

## B.25
```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebFilter("/secure/*")
public class AuthenticationFilter implements Filter {
  public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
      throws IOException, ServletException {
    HttpServletRequest r = (HttpServletRequest) req;
    HttpSession s = r.getSession(false);
    if (s == null || s.getAttribute("username") == null) {
      ((HttpServletResponse) res).sendRedirect(r.getContextPath() + "/login.jsp");
    } else {
      chain.doFilter(req, res);
    }
  }
}
```

## C.1
```html
<!-- student.html -->
<form action="StudentServlet" method="post">
  Roll No: <input type="number" name="Roll_No" required>
  Name: <input name="Name" required>
  Department: <input name="Department" required>
  Marks: <input type="number" name="Marks" required>
  <button>Submit</button>
</form>

// StudentServlet.java
import java.io.*;
import java.sql.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebServlet("/StudentServlet")
public class StudentServlet extends HttpServlet {
  protected void doPost(HttpServletRequest req, HttpServletResponse res) throws IOException {
    res.setContentType("text/html");
    PrintWriter out = res.getWriter();
    Connection con = null;
    PreparedStatement ps = null;
    ResultSet rs = null;
    try {
      Class.forName("oracle.jdbc.driver.OracleDriver");
      con = DriverManager.getConnection(
        "jdbc:oracle:thin:@localhost:1521:xe", "system", "password");
      ps = con.prepareStatement(
        "INSERT INTO STUDENT(Roll_No, Name, Department, Marks) VALUES(?, ?, ?, ?)");
      ps.setInt(1, Integer.parseInt(req.getParameter("Roll_No")));
      ps.setString(2, req.getParameter("Name"));
      ps.setString(3, req.getParameter("Department"));
      ps.setDouble(4, Double.parseDouble(req.getParameter("Marks")));
      ps.executeUpdate();
      ps.close();

      ps = con.prepareStatement(
        "SELECT Roll_No, Name, Department, Marks FROM STUDENT WHERE Marks >= 60");
      rs = ps.executeQuery();
      out.print("<table border='1'><tr><th>Roll_No</th><th>Name</th><th>Department</th><th>Marks</th></tr>");
      while (rs.next()) {
        out.print("<tr><td>" + rs.getInt("Roll_No") + "</td><td>" + rs.getString("Name") +
          "</td><td>" + rs.getString("Department") + "</td><td>" + rs.getDouble("Marks") + "</td></tr>");
      }
      out.print("</table>");
    } catch (SQLException e) {
      out.print("SQL Error: " + e.getMessage());
    } catch (Exception e) {
      out.print("Error: " + e.getMessage());
    } finally {
      try {
        if (rs != null) rs.close();
        if (ps != null) ps.close();
        if (con != null) con.close();
      } catch (SQLException ignored) {}
    }
  }
}
```

## C.2
```xml
<!-- employees.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<employees>
  <employee empId="E101">
    <name>Arnab</name>
    <department>IT</department>
    <designation>Developer</designation>
    <salary>75000</salary>
  </employee>
  <employee empId="E102">
    <name>Priya</name>
    <department>HR</department>
    <designation>Executive</designation>
    <salary>42000</salary>
  </employee>
  <employee empId="E103">
    <name>Rohan</name>
    <department>IT</department>
    <designation>Architect</designation>
    <salary>95000</salary>
  </employee>
</employees>

<!-- employees.xsd -->
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="employees">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="employee" maxOccurs="unbounded">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="name" type="xs:string"/>
              <xs:element name="department" type="xs:string"/>
              <xs:element name="designation" type="xs:string"/>
              <xs:element name="salary">
                <xs:simpleType>
                  <xs:restriction base="xs:decimal">
                    <xs:minExclusive value="0"/>
                  </xs:restriction>
                </xs:simpleType>
              </xs:element>
            </xs:sequence>
            <xs:attribute name="empId" type="xs:string" use="required"/>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>

// EmployeeDOM.java
import javax.xml.parsers.*;
import org.w3c.dom.*;

class EmployeeDOM {
  public static void main(String[] args) throws Exception {
    Document doc = DocumentBuilderFactory.newInstance()
      .newDocumentBuilder().parse("employees.xml");
    NodeList list = doc.getElementsByTagName("employee");
    for (int i = 0; i < list.getLength(); i++) {
      Element e = (Element) list.item(i);
      double salary = Double.parseDouble(
        e.getElementsByTagName("salary").item(0).getTextContent());
      if (salary > 50000) {
        System.out.println(
          e.getAttribute("empId") + " | " +
          e.getElementsByTagName("name").item(0).getTextContent() + " | " +
          e.getElementsByTagName("department").item(0).getTextContent() + " | " +
          e.getElementsByTagName("designation").item(0).getTextContent() + " | " +
          salary
        );
      }
    }
  }
}
```

## C.3
```java
// Product.java
import java.io.Serializable;

public class Product implements Serializable {
  private String productId;
  private String productName;
  private double unitPrice;
  private int quantity;

  public Product() {}

  public Product(String productId, String productName, double unitPrice, int quantity) {
    this.productId = productId;
    this.productName = productName;
    this.unitPrice = unitPrice;
    this.quantity = quantity;
  }

  public String getProductId() { return productId; }
  public void setProductId(String productId) { this.productId = productId; }
  public String getProductName() { return productName; }
  public void setProductName(String productName) { this.productName = productName; }
  public double getUnitPrice() { return unitPrice; }
  public void setUnitPrice(double unitPrice) { this.unitPrice = unitPrice; }
  public int getQuantity() { return quantity; }
  public void setQuantity(int quantity) { this.quantity = quantity; }
}

// CartServlet.java
import java.io.*;
import java.util.*;
import javax.servlet.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebServlet("/CartServlet")
public class CartServlet extends HttpServlet {
  protected void doGet(HttpServletRequest req, HttpServletResponse res)
      throws ServletException, IOException {
    req.setAttribute("products", List.of(
      new Product("P101", "Headphones", 4500, 1),
      new Product("P102", "Keyboard", 3200, 2),
      new Product("P103", "Mouse", 1450, 1)
    ));
    req.getRequestDispatcher("cart.jsp").forward(req, res);
  }
}

<%-- cart.jsp --%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<c:set var="total" value="0"/>
<table border="1">
  <tr><th>ID</th><th>Name</th><th>Unit Price</th><th>Qty</th><th>Subtotal</th></tr>
  <c:forEach var="p" items="${products}">
    <c:set var="sub" value="${p.unitPrice * p.quantity}"/>
    <c:set var="total" value="${total + sub}"/>
    <tr>
      <td>${p.productId}</td>
      <td><c:out value="${p.productName}"/></td>
      <td>${p.unitPrice}</td>
      <td>${p.quantity}</td>
      <td>${sub}</td>
    </tr>
  </c:forEach>
</table>
Total: Rs. ${total}<br>
<c:set var="payable" value="${total > 10000 ? total * 0.90 : total}"/>
<c:if test="${total > 10000}">
  10% Discount: Rs. ${total * 0.10}<br>
</c:if>
Final Payable Amount: Rs. ${payable}
```

## C.4
```html
<!-- login.jsp -->
<form action="LoginServlet" method="post">
  Username: <input name="username" required>
  Password: <input type="password" name="password" required>
  <button>Login</button>
</form>

// LoginServlet.java
import java.io.*;
import java.security.*;
import java.sql.*;
import javax.servlet.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebServlet("/LoginServlet")
public class LoginServlet extends HttpServlet {
  protected void doPost(HttpServletRequest req, HttpServletResponse res)
      throws ServletException, IOException {
    String username = req.getParameter("username");
    String password = req.getParameter("password");
    try {
      Class.forName("oracle.jdbc.driver.OracleDriver");
      try (Connection con = DriverManager.getConnection(
             "jdbc:oracle:thin:@localhost:1521:xe", "system", "password");
           PreparedStatement ps = con.prepareStatement(
             "SELECT PASSWORD FROM USERS WHERE USERNAME = ?")) {
        ps.setString(1, username);
        try (ResultSet rs = ps.executeQuery()) {
          if (rs.next() && MessageDigest.isEqual(
                rs.getBytes("PASSWORD"),
                MessageDigest.getInstance("SHA-256").digest(password.getBytes()))) {
            HttpSession session = req.getSession(true);
            session.setAttribute("username", username);
            res.sendRedirect("secure/dashboard.jsp");
            return;
          }
        }
      }
      res.sendRedirect("login.jsp?error=1");
    } catch (Exception e) {
      throw new ServletException(e);
    }
  }
}

// AuthFilter.java
import java.io.*;
import javax.servlet.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebFilter("/secure/*")
public class AuthFilter implements Filter {
  public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
      throws IOException, ServletException {
    HttpServletRequest r = (HttpServletRequest) req;
    HttpSession s = r.getSession(false);
    if (s == null || s.getAttribute("username") == null) {
      ((HttpServletResponse) res).sendRedirect(r.getContextPath() + "/login.jsp");
    } else {
      chain.doFilter(req, res);
    }
  }
}

// LogoutServlet.java
import java.io.*;
import javax.servlet.annotation.*;
import javax.servlet.http.*;

@WebServlet("/LogoutServlet")
public class LogoutServlet extends HttpServlet {
  protected void doGet(HttpServletRequest req, HttpServletResponse res) throws IOException {
    HttpSession s = req.getSession(false);
    if (s != null) {
      s.invalidate();
    }
    res.sendRedirect("login.jsp");
  }
}
```

## C.5
```java
// AuthCheck.java
import java.sql.*;

class AuthCheck {
  static boolean login(Connection con, String username, String password) throws Exception {
    try (PreparedStatement ps = con.prepareStatement(
           "SELECT * FROM USERS WHERE USERNAME = ? AND PASSWORD = ?")) {
      ps.setString(1, username);
      ps.setString(2, password);
      return ps.executeQuery().next();
    }
  }
}

<%-- comments.jsp --%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<c:forEach var="comment" items="${comments}">
  <p><c:out value="${comment}"/></p>
</c:forEach>
```

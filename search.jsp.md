<%@page import="fjs.cs.action.form.CustomerForm"%>
<%@page import="java.util.List"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Search - Training</title>

    <script>var base = "${pageContext.request.contextPath}";</script>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
	<script src="//code.jquery.com/jquery-1.11.3.min.js"></script>
</head>
<body bgcolor="CCFFFF">
	<%
		List<CustomerForm> list = (List<CustomerForm>) request.getAttribute("list");
	%>
	<div
		style="width: 60%; margin-right: 20%; margin-left: 20%; text-align: center;">
		<h1 align="left" style="color: red;">Training</h1>
		<hr>
		<div id="center">
			<h3 align="left"">Login > Search Customer</h3>
			<div id="1">
				<table align="left">
					<tr>
						<td align="left" width="95%" id="lblUserName"><h4>Welcome <%=request.getSession().getAttribute("username") %></h4></td>
						<td><a href="login.jsp" id="llblLogout">Log Out</a></td>
					</tr>
				</table>
			</div>
			<br>
			<br>
			<p style="padding: 1%;background-color: blue; margin-top: 3%;"></p>
			
			<br> <br>
			
			

			<div id="block-search" style="width: 100%; text-align: left; background-color: #F3F781;">
				<form action="processSearch.do" method="post" id="searchForm"
					name="Form">
					<table align="center" cellpadding="20%;">
						<tr>
							<span id="error" style="color: red;"></span>
						</tr>
						<tr>
							<td >Customer Name</td>
							<td><input type="text" name="customer_Name" id="txtCustomerName"></td>
							<td >Sex</td>
							<td><select name="sex" id="cboSex" >
									<option value=" "> </option>
									<option value="F">F</option>
									<option value="M">M</option>
							</select></td>
							<td>Birthday</td>
							<td><input type="text" size=10%;" name="birthDayStart"
								placeholder="yyyy-mm-dd" id="txtBirthdayForm"></td>
							<td>～</td>
							<td><input type="text" size="10%;" name="birthDayEnd"
								placeholder="yyyy-mm-dd" id="txtBirthdayTo"></td>
							<td><input type="submit" value="Search"
								onclick="return checkBirthday();" id="btnSearch"></td>
						</tr>
					</table>
				</form>
			</div>
			<div>
				<table align="left">
					<tr>
						<td align="left" width="92.2%;" style="padding-top: 2%;"><input type="button" id="btnFirst" value="<<"><input type="button" id="btnPrevious" value="<">Previous</td>
						<td>Next<input type="button" id="btnNext" value=">"><input type="button" id="btnLast" value=">>"></td>
					</tr>
				</table>
			</div>
			<%
				int index = (Integer) request.getAttribute("start");
				int all = (Integer) request.getAttribute("all");
			%>
			<script>
				$('#btnPrevious')
						.click(
								function() {
									var i =
			<%=index%>
				;
									if (i == 0) {
										document.getElementById("btnPrevious").disabled = true;
									} else {
										window.location.href = "<%=request.getContextPath()%>/page.do?start="
												+ (i - 1);
									}
								});
				$('#btnNext')
						.click(
								function() {
									var i =
			<%=index%>
				;
									if ((i * 15) + 15 >=
			<%=all%>
				) {
										document.getElementById("btnNext").disabled = true;
									} else {
										window.location.href = "<%=request.getContextPath()%>/page.do?start="
												+ (i + 1);
									}
								});
				$('#btnFirst')
						.click(
								function() {
									window.location.href = "<%=request.getContextPath()%>/page.do?start=0";
								});
				$('#btnLast')
						.click(
								function() {
									var all =
			<%=all%>
				;
									var index = Math.floor(all / 15);
									window.location.href = "<%=request.getContextPath()%>/page.do?start="
											+ index;
								});
			</script>
			<script>
				function checkBirthday() {
					var start = document.Form.birthDayStart.value;
					var end = document.Form.birthDayEnd.value;
					var rxDatePattern = /^\d{4}\-(0?[1-9]|1[012])\-(0?[1-9]|[12][0-9]|3[01])$/;
					if (document.Form.birthDayStart.value === ""
							&& document.Form.birthDayEnd.value === "") {
						return true;
					} else {
						if (start.match(rxDatePattern)) {
							if (end.match(rxDatePattern)) {
								var date1 = new Date(start);
								var date2 = new Date(end);
								if (date2 > date1) {
									return true;
								} else {
									alert("There is an error in the range input of Birthday");
								}
							} else {
								alert("Invalid Birthday (To)");
							}
						} else {
							alert("Invalid Birthday (From)");
						}
					}
					return false;
				}
			</script>
			<div style="width: 100%; text-align: center; background-color: #F3F781;">
			<table  align="left" width="100%" cellpadding="10%;" style="margin-top: 3%;margin-bottom: 3%;">
				<tr bgcolor="red;"style="text-align: left;">
					<th><input type="checkbox" onchange="checkAll(this)" id="chkAll"></th>
					<th id="llblCustomerID">Customer ID</th>
					<th id="lblCustomerName">Customer Name</th>
					<th id="lblSex">Sex</th>
					<th id="lblBirthday">Birthday</th>
					<th id="lblAddress">Address</th>
				</tr>
				<%
					int count = 0;
					for (CustomerForm cus : list) {
						count ++;
				%>
				<tr class="listUser_<%=count%2 %>" style="text-align: left;">
					<td id="chkDetail"><input type="checkbox" value="<%=cus.getCustomer_Id()%>">
					</td>
					<td ><a href="edit.do?id=<%=cus.getCustomer_Id()%>"><%=cus.getCustomer_Id()%></a></td>
					<td ><%=cus.getCustomer_Name()%></td>
					<td ><%=cus.getSex()%></td>
					<td ><%=cus.getBirthDay()%></td>
					<td ><%=cus.getAddress()%></td>
				</tr>
				<%
					}
				%>
			</table>

		</div>
		<div id="block_button" style="padding: 2%;">
			<table>
			<td>	<input type="button" value="Add New" class="button" onclick="location.href='add.do'" id="btnAddnew"><td>
				
			<td>	<input type="submit" name="actionMethod" id="btnDelete"
					value="Delete"></td>
			</table>
		</div>
		<div id="footer" align="left">
			<hr>
			<label> Copyright (c) 2000-2008 FUJINET, All Rights Reserved.</label>
		</div>
	</div>
	<script>
		$('#btnDelete')
				.click(
						function() {
							var r = confirm("Do you like freetuts.net");
							if (r == true) {
								var selected = "";
								$("input[type=checkbox]:checked").each(
										function() {
											selected = selected + "-"
													+ $(this).val();
										});
								$
										.ajax({
											url : "<%=request.getContextPath()%>/delete.do?data="
													+ selected,
											type : 'POST',
											success : function(data) {
												alert("削除 :" + selected
														+ " 行を選択してください。");
												window.location.reload();
											},
											error : function(xhr, status, error) {
												alert('データの更新に問題があります');
											}
										});
							} else {
								return;
							}
						});
		function enableEditDelete() {
			document.getElementById('editbutton').disabled = false;
			document.getElementById('deletebutton').disabled = false;
		}
		function checkAll(ele) {
		     var checkboxes = document.getElementsByTagName('input');
		     if (ele.checked) {
		         for (var i = 0; i < checkboxes.length; i++) {
		             if (checkboxes[i].type == 'checkbox') {
		                 checkboxes[i].checked = true;
		             }
		         }
		     } else {
		         for (var i = 0; i < checkboxes.length; i++) {
		             console.log(i)
		             if (checkboxes[i].type == 'checkbox') {
		                 checkboxes[i].checked = false;
		             }
		         }
		     }
		 }
	</script>
	<style>
		.listUser_0{
		background-color:#CCFFFF;
		}
		.listUser_1{
		background-color:#FFFFFF;
		}
		table {
		border-collapse: collapse;
	}
	</style>
	
</body>
</html>
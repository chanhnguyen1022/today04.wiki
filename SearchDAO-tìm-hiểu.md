package fjs.cs.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;

import fjs.cs.common.ConnectDB;
import fjs.cs.action.form.CustomerForm;
import fjs.cs.action.form.SearchForm;

public class SearchDAO {
	ConnectDB connectDB = new ConnectDB();
	Connection conn = null;
	PreparedStatement ps = null;
	ResultSet rs = null;

	public List<CustomerForm> searchCustomer(SearchForm searchForm) {
		List<CustomerForm> listCustomer = null ;
		CustomerForm customerForm = null;

		Connection conn = connectDB.getConnection();
		String sql = "SELECT CUSTOMER_ID,CUSTOMER_NAME,SEX,BIRTHDAY,ADDRESS FROM MSTCUSTOMER WHERE ";

		if (searchForm.getCustomer_Name()!=null || searchForm.getCustomer_Name() !=""){
		sql += "CUSTOMER_NAME like ?";
		} 
		if (!searchForm.getSex().equals("")){
		sql += "AND SEX = ?";
		}
		if (searchForm.getBirthDayStart()!= null || searchForm.getBirthDayStart() !=""){
		sql += "AND BIRTHDAY >= ?";
		}

		try {

		PreparedStatement st = conn.prepareStatement(sql);

		if (searchForm.getCustomer_Name()!=null || searchForm.getCustomer_Name()!=""){
		st.setString(1, "%" + searchForm.getCustomer_Name()+ "%" );
		} 
		if (!searchForm.getSex().equals("")){
		st.setString(2, searchForm.getSex());
		}
		if (searchForm.getBirthDayStart()!= null || searchForm.getBirthDayStart()!= ""){
		st.setString(3, searchForm.getBirthDayStart()); 
		}


		ResultSet rs = st.executeQuery();

		listCustomer = new ArrayList<CustomerForm>();

		while (rs.next()) {
		String sex = "";
		if (rs.getString("SEX").equals("0")) {
		sex = "Male";
		} else if (rs.getString("SEX").equals("1")) {
		sex = "Female";
		} else {
		sex = rs.getString("SEX");
		}

		customerForm = new CustomerForm();
		customerForm.setCustomer_Name((rs.getString("CUSTOMER_NAME")));
		customerForm.setCustomer_Id((rs.getInt("CUSTOMER_ID")));
		customerForm.setSex(sex);
		customerForm.setBirthDay((rs.getString("BIRTHDAY")));
		customerForm.setAddress(rs.getString("ADDRESS"));

		listCustomer.add(customerForm);
		}

		rs.close();
		conn.close();

		} catch (SQLException e) {
		System.out.println("Exception is :" +e);
		}

		return listCustomer; 
		}
}

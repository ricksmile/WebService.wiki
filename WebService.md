WebService 添加流程

1.在CommonObject\CommonEnum.cs 加入參數名稱
  
   `public enum BACMethodName`
    `{`
        `SearchAccount,`
        `UpdateAccount,`
        `ODSelectSystemCodeDetail,`
        `...`
    `}`

2.MasterPage\mpHeader.master.cs 讀取WebConfig
   `if (System.Web.Configuration.WebConfigurationManager.AppSettings["MainWebServiceURL"].ToString() != "")`
        `{`
            `HiddenField hfdBaseWebServiceURL = (HiddenField)this.FindControl("hfdBaseWebServiceURL");`
            `hfdBaseWebServiceURL.Value = System.Web.Configuration.WebConfigurationManager.AppSettings["MainWebServiceURL"].ToString();`
        `}`
      
        其中 hfdBaseWebServiceURL就是要抓webConfig的 webservice 位置
      網址:http://localhost:52427/WebService/WebServiceBroker.asmx/BaseFunctionReturnDataTable

3.js\js-mpHeader.js 傳10個參數值給 webservice 回傳資料
   `$.ajax({`
        `type: 'POST',`
        `datType: "xml",`
        `url: $("#hfdBaseWebServiceURL").val(),`
        `data: 'strMethodName=' + strMethodName`
                        `+ '&strInput01=' + strInput01`
                        `+ '&strInput02=' + strInput02`
                        `+ '&strInput03=' + strInput03`
                        `+ '&strInput04=' + strInput04`
                        `+ '&strInput05=' + strInput05`
                        `+ '&strInput06=' + strInput06`
                        `+ '&strInput07=' + strInput07`
                        `+ '&strInput08=' + strInput08`
                        `+ '&strInput09=' + strInput09`
                        `+ '&strInput10=' + strInput10,...`
          $("#hfdBaseWebServiceURL").val() 是指抓mpHeader.master.cs的hfdBaseWebServiceURL.Value
          主要是抓 webservice 位置

4.WebService\WebServiceBroker.asmx.cs 定義 dataTable  呼叫 BACBroker.cs 定義
            
` public System.Data.DataTable BaseFunctionReturnDataTable(string strMethodName, string strInput01, string strInput02, string strInput03, string strInput04, string strInput05`
            `, string strInput06, string strInput07, string strInput08, string strInput09, string strInput10)`
        `{`

            `//檢查Session是否存在`
            `if (!isvalid())`
                `return null;`

            `//取得Sesssion`
            `string strEnterpriseID = Session["EnterpriseID"].ToString();`
            `string strUserID = Session["UserID"].ToString();`
            `string strUserCulture = Session["Culture"].ToString();`
            
            `#region 取得參數`
            `parameters.Add(strInput01);`
            `parameters.Add(strInput02);`
            `parameters.Add(strInput03);`
            `parameters.Add(strInput04);`
            `parameters.Add(strInput05);`
            `parameters.Add(strInput06);`
            `parameters.Add(strInput07);`
            `parameters.Add(strInput08);`
            `parameters.Add(strInput09);`
            `parameters.Add(strInput10);`
            `#endregion 取得參數`

            `switch (strMethodName) //根據方法名稱,判斷要用哪個程式執行`
            `{`
                     `case "JSmpHeader_CreateHTMMenu":`
                    `{`
                        `//連線到後端  `
                        `parameters[0] = System.Web.Configuration.WebConfigurationManager.AppSettings["MenuAlwaysShow"].ToString();`
                        `dsReturn = BACBroker.CallBACMethod(BACMethodName.JSmpHeader_CreateHTMMenu, ref  bacRuntimeResult, ref bacLogicResult, ref  bacRuntimeMessage, ref bacLogicMessage, dsReturn, parameters, strEnterpriseID, strUserID, strUserCulture);`

                        `#region 執行結果展示`
                        `return setResult(dsReturn);`
                        `#endregion 執行結果展示`
                    `}...`
5.BAC\BACBroker.cs   呼叫BACCommon.cs 定義
   
 `public static DataSet CallBACMethod(BACMethodName bacMethodName,ref BACRuntimeResult bacRuntimeResult,ref BACLogicResult bacLogicResult,ref ArrayList bacRuntimeMessage,ref ArrayList bacLogicMessage, DataSet dataSet, ArrayList parameters, String strSystemEnterpriseID, String strSystemUserID, String strSystemCulture)`
        `{`
            `#region 初始化`
            `System.Web.UI.Page aa = new System.Web.UI.Page();`
            `string qwe = "";`
            `//aa.EnableViewState = true;`
            `qwe = (string)aa.Session["userID"];`
            `//aa.Session["enterpriseID"] = parameters[2].ToString();`
     
            `bacRuntimeResult = BACRuntimeResult.Success;`
            `bacLogicResult = BACLogicResult.Success;`
            `bacRuntimeMessage=new ArrayList();`
            `bacLogicMessage = new ArrayList();`
            `#endregion 初始化`

            `switch (bacMethodName) //根據方法名稱,判斷要用哪個程式執行`
            `{`
                   `case BACMethodName.JSmpHeader_CreateHTMMenu:`
                    `{`
                        `BACCommon bacApplication = new BACCommon();`
                        `return bacApplication.JSmpHeader_CreateHTMMenu(ref bacRuntimeResult, ref bacLogicResult, ref bacRuntimeMessage, ref bacLogicMessage, dataSet, parameters, strSystemEnterpriseID, strSystemUserID, strSystemCulture);`
                    `}`

6.DBAC\BACCommon.cs 其中他的變數名稱與 CommonEnum.cs 變數名稱相同
     `public DataSet JSmpHeader_CreateHTMMenu(ref BACRuntimeResult bacRuntimeResult, ref BACLogicResult bacLogicResult, ref ArrayList bacRuntimeMessage, ref ArrayList bacLogicMessage, DataSet dataSet, ArrayList parameters, String strSystemEnterpriseID, String strSystemUserID, String strSystemCulture)`
        `{`
            `#region 起始參數`
            `DataSet dsReturn = null; //回傳DS(處理過)`
            `String strConnection = "";`
            `DAC.DBConnControler dbConnControler = new DAC.DBConnControler();`
            `#endregion 起始參數`

            `#region 主要程式流程`
            `try`
            `{`
                `using (TransactionScope scope = new TransactionScope())`
                `{`
                    `#region 主要邏輯===================================`
                    `//建立連線`
                    `strConnection = System.Configuration.ConfigurationManager.ConnectionStrings["MainDBConnection"].ConnectionString; //`
                    `SqlConnection conn = (SqlConnection)dbConnControler.GetDBConnection(ref bacRuntimeResult, ref bacRuntimeMessage, strConnection);`

                    `//存取資料庫/資料運算與處理`
                    `if (bacRuntimeResult != BACRuntimeResult.Fail)`
                    `{`
                        `#region    取得前端傳過來的參數`
                        `string StrMenuAlwaysShow = "N";`
                        `for (int i = 0; i <= parameters.Count - 1; i++)`
                        `{`
                            `if (parameters[i] != null)`
                            `{`
                                `if (i == 0)`
                                    `StrMenuAlwaysShow = parameters[i].ToString();`

                            `}`
                        `}`
                        `#endregion    取得前端傳過來的參數`

                        `#region 組成SQL Command參數)`
                        `ArrayList alSQLParameters = new ArrayList();`
                        `ArrayList alSQLParametersRow = new ArrayList();`
                        `//(1)`
                        `alSQLParametersRow = new ArrayList(); //起始化暫存陣列(row)`
                        `//alSQLParametersRow.Add(SqlDbType.Text); //資料類型`
                        `//alSQLParametersRow.Add(15); //資料長度`
                        `alSQLParametersRow.Add("@ENTERPRISEID"); //代碼`
                        `alSQLParametersRow.Add(strSystemEnterpriseID); //數值`
                        `alSQLParameters.Add(alSQLParametersRow); //儲存本段參數`

                        `//(2)`
                        `alSQLParametersRow = new ArrayList(); //起始化暫存陣列(row)`
                        `//alSQLParametersRow.Add(SqlDbType.Text); //資料類型`
                        `//alSQLParametersRow.Add(30); //資料長度`
                        `alSQLParametersRow.Add("@USERID"); //代碼`
                        `alSQLParametersRow.Add(strSystemUserID); //數值`
                        `alSQLParameters.Add(alSQLParametersRow); //儲存本段參數`
                        `#endregion 組成SQL Command參數)`

                        `//組成SQL字串`
                        `//結合MODULE+USER_MODULE+ROLE_MODULE三個資料表(UNION)`
                        `string strSQLString = "SELECT rank() over(order by PARENT_SEQUENCE,SORT_SEQUENCE,PARENT_NODE,CHILD_NODE) as NOTEID ";`
                        `strSQLString += "            ,ENTERPRISEID,PARENT_NODE,CHILD_NODE,PARENT_SEQUENCE,SORT_SEQUENCE,CHILD_NAME,ICON_IMAGE_URL,FORM_PAGE_URL ";`
                        `strSQLString += "           ,(SELECT TOP 1 CHILD_NAME FROM MODULE M WHERE M.ENTERPRISEID=INNTERTABLE.ENTERPRISEID AND M.CHILD_NODE=INNTERTABLE.PARENT_NODE) AS PARENT_NAME ";`
                        `strSQLString += "           ,(SELECT COUNT(*) FROM MODULE M WHERE M.ENTERPRISEID=INNTERTABLE.ENTERPRISEID AND M.PARENT_NODE=INNTERTABLE.CHILD_NODE) AS CHILD_NODE_COUNT ";`
                       
                        `strSQLString += " FROM( ";`
                                            `//如果設定MENU網頁不管有沒有權限都秀出來者`
                        `strSQLString += "   select ENTERPRISEID,PARENT_NODE,CHILD_NODE,PARENT_SEQUENCE,SORT_SEQUENCE,CHILD_NAME,ICON_IMAGE_URL,FORM_PAGE_URL ";`
                        `strSQLString += "      FROM MODULE  ";`
                        `strSQLString += "      WHERE 1=1 ";`
                        `strSQLString += "       AND ENTERPRISEID=N'" + strSystemEnterpriseID + "' ";`
                        `strSQLString += "       AND '" + StrMenuAlwaysShow + "'='Y' "; //CONFIG中設定MENU網頁不管有沒有權限都要顯示`
                        `strSQLString += "       AND SHOW_ON_MENU='Y'  ";  //設定為顯示在menu者`
                        `strSQLString += "   UNION ";`
                                            `//單一網頁不須帳號驗證者`
                        `strSQLString += "   select ENTERPRISEID,PARENT_NODE,CHILD_NODE,PARENT_SEQUENCE,SORT_SEQUENCE,CHILD_NAME,ICON_IMAGE_URL,FORM_PAGE_URL ";`
                        `strSQLString += "      FROM MODULE  ";`
                        `strSQLString += "      WHERE 1=1 ";`
                        `strSQLString += "       AND ENTERPRISEID=N'" + strSystemEnterpriseID + "' ";`
                        `strSQLString += "       AND NEED_VERIFICATION='N' "; //設定為不須驗證者`
                        `strSQLString += "       AND SHOW_ON_MENU='Y'  ";  //設定為顯示在menu者`
                        `strSQLString += "   UNION ";`
                                            `//使用者權限`
                        `strSQLString += "   SELECT UM.ENTERPRISEID,UM.PARENT_NODE,UM.CHILD_NODE  ";`
                        `strSQLString += "       ,M.PARENT_SEQUENCE,M.SORT_SEQUENCE,M.CHILD_NAME,M.ICON_IMAGE_URL,M.FORM_PAGE_URL ";`
                        `strSQLString += "     FROM USER_MODULE UM ";`
                        `strSQLString += "     LEFT OUTER JOIN MODULE M ON UM.ENTERPRISEID=M.ENTERPRISEID AND UM.PARENT_NODE=M.PARENT_NODE AND UM.CHILD_NODE=M.CHILD_NODE ";`
                        `strSQLString += "     WHERE UM.ENTERPRISEID= @ENTERPRISEID AND UM.USERID=@USERID";`
                        `strSQLString += "     AND UM.RIGHT_SELECT='Y'  "; //有讀取權限者`
                        `strSQLString += "     AND M.SHOW_ON_MENU='Y'  ";  //設定為顯示在menu者`
                        `strSQLString += "   UNION ";`
                                            `//使用者群組權限`
                        `strSQLString += "   SELECT RM.ENTERPRISEID,RM.PARENT_NODE,RM.CHILD_NODE  ";`
                        `strSQLString += "       ,M.PARENT_SEQUENCE,M.SORT_SEQUENCE,M.CHILD_NAME,M.ICON_IMAGE_URL,M.FORM_PAGE_URL ";`
                        `strSQLString += "     FROM ROLE_MODULE RM ";`
                        `strSQLString += "     INNER JOIN MODULE M ON RM.ENTERPRISEID=M.ENTERPRISEID AND RM.PARENT_NODE=M.PARENT_NODE AND RM.CHILD_NODE=M.CHILD_NODE ";`
                        `strSQLString += "     INNER JOIN USER_MASTER UM ON UM.ENTERPRISEID=RM.ENTERPRISEID AND UM.ROLEID=RM.ROLEID  ";`
                        `strSQLString += "     WHERE RM.ENTERPRISEID= @ENTERPRISEID AND UM.USERID=@USERID";`
                        `strSQLString += "       AND RM.RIGHT_SELECT='Y'  ";  //有讀取權限者`
                        `strSQLString += "       AND M.SHOW_ON_MENU='Y'  ";  //設定為顯示在menu者`
                        `strSQLString += " ) INNTERTABLE ";`
                        `strSQLString += " ORDER BY PARENT_SEQUENCE,SORT_SEQUENCE ";`

                        
                        `//執行SQL   `
                        `dsReturn = DAC.ConnectDB.SqlQueryWithParmeter(ref bacRuntimeResult, ref bacRuntimeMessage, strSQLString, conn, alSQLParameters);`
                        `//dsReturn = DAC.ConnectDB.SqlQuery(ref bacRuntimeResult, ref bacRuntimeMessage, strSQLString, conn);`
                    `}`

                    `//關閉連線`
                    `dbConnControler.CloseDBConnection(ref bacRuntimeResult, ref bacRuntimeMessage, conn);`
                    `#endregion 主要邏輯===================================`

                    `//全部成功才commit-成功之處理`
                    `if (bacRuntimeResult != BACRuntimeResult.Fail)`
                    `{`
                        `scope.Complete();    //一定要寫,不可忘記                   `
                    `}`
                `} //scope.Dispose() 則h由DN交Da易o管T理z員u認可Di交Da易o的o實e際U作±@業P~，A`
                `return dsReturn; //回傳到BACBroker`
            `}`
  

     
  
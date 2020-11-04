library(XML)
for(i in LAWD_CD) {
  print
  for(l in DEAL_YMD) {
    # 인증키 

        url <- paste0('http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=',i,'&DEAL_YMD=',l,'&serviceKey=',API_KEY,'&numOfRows=100000')
    raw.data <- xmlTreeParse(url, useInternalNodes = TRUE)
    xml_rootNode <- try(xmlRoot(raw.data))
    xml_result <- xmlToDataFrame(xml_rootNode[[2]][['items']])
    df <- rbind(df, xml_result)
  }
}
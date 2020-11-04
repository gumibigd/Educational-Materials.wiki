
R version 4.0.3 (2020-10-10) -- "Bunny-Wunnies Freak Out"
Copyright (C) 2020 The R Foundation for Statistical Computing
Platform: x86_64-w64-mingw32/x64 (64-bit)

R은 자유 소프트웨어이며, 어떠한 형태의 보증없이 배포됩니다.
또한, 일정한 조건하에서 이것을 재배포 할 수 있습니다.
배포와 관련된 상세한 내용은 'license()' 또는 'licence()'을 통하여 확인할 수 있습니다.

R은 많은 기여자들이 참여하는 공동프로젝트입니다.
'contributors()'라고 입력하시면 이에 대한 더 많은 정보를 확인하실 수 있습니다.
그리고, R 또는 R 패키지들을 출판물에 인용하는 방법에 대해서는 'citation()'을 통해 확인하시길 부탁드립니다.

'demo()'를 입력하신다면 몇가지 데모를 보실 수 있으며, 'help()'를 입력하시면 온라인 도움말을 이용하실 수 있습니다.
또한, 'help.start()'의 입력을 통하여 HTML 브라우저에 의한 도움말을 사용하실수 있습니다
R의 종료를 원하시면 'q()'을 입력해주세요.

[Workspace loaded from C:/workspace2/Rlab_Project/.RData]

> # 3)반복문으로 지역/연월별 API 호출 
> # 지역별/년월일 데이터 수집
> install.packages("XML")
WARNING: Rtools is required to build R packages but is not currently installed. Please download and install the appropriate version of Rtools before proceeding:

https://cran.rstudio.com/bin/windows/Rtools/
Installing package into ‘C:/Users/USER/Documents/R/win-library/4.0’
(as ‘lib’ is unspecified)
URL 'https://cran.rstudio.com/bin/windows/contrib/4.0/XML_3.99-0.5.zip'을 시도합니다
Content type 'application/zip' length 4257843 bytes (4.1 MB)
downloaded 4.1 MB

package ‘XML’ successfully unpacked and MD5 sums checked

The downloaded binary packages are in
	C:\Users\USER\AppData\Local\Temp\Rtmp6TBo68\downloaded_packages
> library(XML)
> API_KEY <- 'AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D'
> # 지역코드(LAWD_CD) 목록 생성
> library(dplyr)

다음의 패키지를 부착합니다: ‘dplyr’

The following objects are masked from ‘package:stats’:

    filter, lag

The following objects are masked from ‘package:base’:

    intersect, setdiff, setequal, union

> region_cd <- read.csv('region_cd.csv')
> # %>% : 파이프 연산자(오퍼레이터)
> install.packages("stringr")
WARNING: Rtools is required to build R packages but is not currently installed. Please download and install the appropriate version of Rtools before proceeding:

https://cran.rstudio.com/bin/windows/Rtools/
Installing package into ‘C:/Users/USER/Documents/R/win-library/4.0’
(as ‘lib’ is unspecified)
URL 'https://cran.rstudio.com/bin/windows/contrib/4.0/stringr_1.4.0.zip'을 시도합니다
Content type 'application/zip' length 216277 bytes (211 KB)
downloaded 211 KB

package ‘stringr’ successfully unpacked and MD5 sums checked

The downloaded binary packages are in
	C:\Users\USER\AppData\Local\Temp\Rtmp6TBo68\downloaded_packages
> library(stringr)
> LAWD_CD <- region_cd %>% filter(str_detect(region, "서울특별시"))
> API_KEY <- 'AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D'
> for(i in LAWD_CD) {
+   print
+   for(l in DEAL_YMD) {
+     url <- paste0('http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=',i,'&DEAL_YMD=',l,'&serviceKey=',API_KEY,'&numOfRows=1000000')
+     raw.data <- xmlTreeParse(url,useInternalNodes = TRUE)
+     xml_rootNode <- try(xmlRoot(raw.data))
+     xml_result <- xmlToDataFrame(xml_rootNode[[2]][['items']])
+     df <- rbind(df, xml_result)
+   }
+ }
에러: XML content does not seem to be XML: 'eDev?LAWD_CD=서울특별시&DEAL_YMD=201001&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=1000000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시종로구&DEAL_YMD=201001&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=1000000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시중구&DEAL_YMD=201001&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=1000000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시용산구&DEAL_YMD=201001&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D
> for(i in LAWD_CD) {
+   print
+   for(l in DEAL_YMD) {
+     # 인증키 
+     
+     url <- paste0('http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=',i,'&DEAL_YMD=',l,'&serviceKey=',API_KEY,'&numOfRows=100000')
+     raw.data <- xmlTreeParse(url, useInternalNodes = TRUE)
+     xml_rootNode <- try(xmlRoot(raw.data))
+     xml_result <- xmlToDataFrame(xml_rootNode[[2]][['items']])
+     df <- rbind(df, xml_result)
+   }
+ }
에러: XML content does not seem to be XML: 'eDev?LAWD_CD=서울특별시&DEAL_YMD=201001&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=100000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시종로구&DEAL_YMD=201001&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=100000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시중구&DEAL_YMD=201001&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=100000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시용산구&DEAL_YMD=201001&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D
> temp <- merge(c(2019:2020),c(1:12))
> temp$y <- if_else(temp$y<10, paste0(0,temp$y), as.character(temp$y))
> temp
      x  y
1  2019 01
2  2020 01
3  2019 02
4  2020 02
5  2019 03
6  2020 03
7  2019 04
8  2020 04
9  2019 05
10 2020 05
11 2019 06
12 2020 06
13 2019 07
14 2020 07
15 2019 08
16 2020 08
17 2019 09
18 2020 09
19 2019 10
20 2020 10
21 2019 11
22 2020 11
23 2019 12
24 2020 12
> DEAL_YMD <- paste0(temp$x, temp$y) %>% as.integer()
> DEAL_YMD
 [1] 201901 202001 201902 202002 201903 202003 201904 202004
 [9] 201905 202005 201906 202006 201907 202007 201908 202008
[17] 201909 202009 201910 202010 201911 202011 201912 202012
> # 3)반복문으로 지역/연월별 API 호출 
> # 지역별/년월일 데이터 수집
> install.packages("XML")
Error in install.packages : Updating loaded packages

Restarting R session...

> install.packages("XML")
WARNING: Rtools is required to build R packages but is not currently installed. Please download and install the appropriate version of Rtools before proceeding:

https://cran.rstudio.com/bin/windows/Rtools/
Installing package into ‘C:/Users/USER/Documents/R/win-library/4.0’
(as ‘lib’ is unspecified)
URL 'https://cran.rstudio.com/bin/windows/contrib/4.0/XML_3.99-0.5.zip'을 시도합니다
Content type 'application/zip' length 4257843 bytes (4.1 MB)
downloaded 4.1 MB

package ‘XML’ successfully unpacked and MD5 sums checked

The downloaded binary packages are in
	C:\Users\USER\AppData\Local\Temp\RtmpmUXUoy\downloaded_packages
> library(XML)
> API_KEY <- 'AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D'
> for(i in LAWD_CD) {
+   print
+   for(l in DEAL_YMD) {
+     # 인증키 
+     
+     url <- paste0('http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=',i,'&DEAL_YMD=',l,'&serviceKey=',API_KEY,'&numOfRows=100000')
+     raw.data <- xmlTreeParse(url, useInternalNodes = TRUE)
+     xml_rootNode <- try(xmlRoot(raw.data))
+     xml_result <- xmlToDataFrame(xml_rootNode[[2]][['items']])
+     df <- rbind(df, xml_result)
+   }
+ }
에러: XML content does not seem to be XML: 'eDev?LAWD_CD=서울특별시&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=100000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시종로구&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=100000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시중구&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=100000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시용산구&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D
> for(i in LAWD_CD) {
+   print
+   for(l in DEAL_YMD) {
+     # 인증키 
+     
+     url <- paste0('http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=',i,'&DEAL_YMD=',l,'&serviceKey=',API_KEY,'&numOfRows=100')
+     raw.data <- xmlTreeParse(url, useInternalNodes = TRUE)
+     xml_rootNode <- try(xmlRoot(raw.data))
+     xml_result <- xmlToDataFrame(xml_rootNode[[2]][['items']])
+     df <- rbind(df, xml_result)
+   }
+ }
에러: XML content does not seem to be XML: 'eDev?LAWD_CD=서울특별시&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=100
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시종로구&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=100
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시중구&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=100
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시용산구&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRow
> for(i in LAWD_CD) {
+   print
+   for(l in DEAL_YMD) {
+     # 인증키 
+     
+     url <- paste0('http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=',i,'&DEAL_YMD=',l,'&serviceKey=',API_KEY,'&numOfRows=1000000')
+     raw.data <- xmlTreeParse(url, useInternalNodes = TRUE)
+     xml_rootNode <- try(xmlRoot(raw.data))
+     xml_result <- xmlToDataFrame(xml_rootNode[[2]][['items']])
+     df <- rbind(df, xml_result)
+   }
+ }
에러: XML content does not seem to be XML: 'eDev?LAWD_CD=서울특별시&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=1000000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시종로구&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=1000000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시중구&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D%3D&numOfRows=1000000
http://openapi.molit.go.kr/OpenAPI_ToolInstallPackage/service/rest/RTMSOBJSvc/getRTMSDataSvcAptTradeDev?LAWD_CD=서울특별시용산구&DEAL_YMD=201901&serviceKey=AB1yYF1WDI5Let6y6I2eaWGXbHRk9%2BAC2Jxruk%2Fk1vmmPFwftYEif3SltN3MFANAKipyRmAUTBwNegXfEoHzqQ%3D
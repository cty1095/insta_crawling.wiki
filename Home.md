# 오픈소스소프트웨어 팀프로젝트
## 프로젝트 설명
인스타그램을 크롤링하여 얻은 정보로 웹사이트 만들기
## 인스타 크롤링
### 사용한 오픈소스,모듈
selenium , beautifulsoup4 , pandas , openpyxl
### 로그인
driver = webdriver.Chrome('./chromedriver.exe')
url = 'https://www.instagram.com'
driver.get(url)
time.sleep(5)

email = 'ID'
input_id = driver.find_elements(By.CSS_SELECTOR, 'input')[0]
input_id.clear()
input_id.send_keys(email)


password = 'PW'
input_pw = driver.find_elements(By.CSS_SELECTOR, 'input')[1]
input_pw.clear()
input_pw.send_keys(password)
input_pw.submit()

time.sleep(5)

### 첫 게시물
### 두번째 게시물
### 본문
### 엑셀화

## 웹사이트
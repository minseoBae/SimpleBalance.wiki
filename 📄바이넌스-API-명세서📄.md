# API 명세서



# 요청 주소

| 항목              | 내용                                                                                                           |
|-------------------|----------------------------------------------------------------------------------------------------------------|
| **요청주소(URL)**   |- http://openapi.foodsafetykorea.go.kr/api/keyId/serviceId/dataType/startIdx/endIdx|
| **URL 샘플**| http://openapi.foodsafetykorea.go.kr/api/sample/COOKRCP01/xml/1/5|
| **URL 설명**| - 추가 요청 인자가 없을 경우: http://openapi.foodsafetykorea.go.kr/api/인증키/서비스명/요청파일타입/요청시작위치/요청종료위치<br> - 추가 요청 인자가 있을 경우: http://openapi.foodsafetykorea.go.kr/api/인증키/서비스명/요청파일타입/요청시작위치/요청종료위치/변수명=값&변수명=값2 |
| **예시**| http://openapi.foodsafetykorea.go.kr/api/sample/COOKRCP01/xml/1/5/RCP_NM=값&RCP_PARTS_DTLS=값&CHNG_DT=값&RCP_PAT2=값 |

# 요청 파라미터
| 번호 | 파라미터명        | 타입     | 설명                                               |
|------|-------------------|----------|----------------------------------------------------|
| 1    | keyId             | STRING(필수)  | 인증키. OpenAPI에서 발급된 인증키                        |
| 2    | serviceId         | STRING(필수)  | 서비스명. 요청 대상인 해당 서비스명                    |
| 3    | dataType          | STRING(필수)  | 요청파일 타입. xml: xml 파일, json: json 파일            |
| 4    | startIdx          | STRING(필수)  | 요청 시작 위치. 정수 입력                               |
| 5    | endIdx            | STRING(필수)  | 요청 종료 위치. 정수 입력                               |
| 6    | RCP_NM            | STRING(선택)  | 메뉴명. 추가 파라미터 값                                 |
| 7    | RCP_PARTS_DTLS    | STRING(선택)  | 재료 정보1. 추가 파라미터 값                              |
| 8    | CHNG_DT           | STRING(선택)  | 변경일자(YYYYMMDD). 변경일자 기준 이후 자료를 출력한다. |
| 9    | RCP_PAT2          | STRING(선택)  | 요리 종류(ex: 반찬, 국, 후식 등). 추가 파라미터 값       |

# 응답 파라미터

| 번호 | 파라미터명           | 설명                  |
|------|----------------------|-----------------------|
| 1    | RCP_SEQ              | 일련번호               |
| 2    | RCP_NM               | 메뉴명                 |
| 3    | RCP_WAY2             | 조리방법               |
| 4    | RCP_PAT2             | 요리 종류              |
| 5    | INFO_WGT             | 중량(1인분)            |
| 6    | INFO_ENG             | 열량                   |
| 7    | INFO_CAR             | 탄수화물               |
| 8    | INFO_PRO             | 단백질                 |
| 9    | INFO_FAT             | 지방                   |
| 10   | INFO_NA              | 나트륨                 |
| 11   | HASH_TAG             | 해시태그               |
| 12   | ATT_FILE_NO_MAIN     | 이미지경로(소)         |
| 13   | ATT_FILE_NO_MK       | 이미지경로(대)         |
| 14   | RCP_PARTS_DTLS       | 재료 정보              |
| 15   | MANUAL01             | 만드는 법 01           |
| 16   | MANUAL_IMG01         | 만드는 법 이미지 01    |
| 17   | MANUAL02             | 만드는 법 02           |
| 18   | MANUAL_IMG02         | 만드는 법 이미지 02    |
| 19   | MANUAL03             | 만드는 법 03           |
| 20   | MANUAL_IMG03         | 만드는 법 이미지 03    |
| 21   | MANUAL04             | 만드는 법 04           |
| 22   | MANUAL_IMG04         | 만드는 법 이미지 04    |
| 23   | MANUAL05             | 만드는 법 05           |
| 24   | MANUAL_IMG05         | 만드는 법 이미지 05    |
| 25   | MANUAL06             | 만드는 법 06           |
| 26   | MANUAL_IMG06         | 만드는 법 이미지 06    |
| 27   | MANUAL07             | 만드는 법 07           |
| 28   | MANUAL_IMG07         | 만드는 법 이미지 07    |
| 29   | MANUAL08             | 만드는 법 08           |
| 30   | MANUAL_IMG08         | 만드는 법 이미지 08    |
| 31   | MANUAL09             | 만드는 법 09           |
| 32   | MANUAL_IMG09         | 만드는 법 이미지 09    |
| 33   | MANUAL10             | 만드는 법 10           |
| 34   | MANUAL_IMG10         | 만드는 법 이미지 10    |
| 35   | MANUAL11             | 만드는 법 11           |
| 36   | MANUAL_IMG11         | 만드는 법 이미지 11    |
| 37   | MANUAL12             | 만드는 법 12           |
| 38   | MANUAL_IMG12         | 만드는 법 이미지 12    |
| 39   | MANUAL13             | 만드는 법 13           |
| 40   | MANUAL_IMG13         | 만드는 법 이미지 13    |
| 41   | MANUAL14             | 만드는 법 14           |
| 42   | MANUAL_IMG14         | 만드는 법 이미지 14    |
| 43   | MANUAL15             | 만드는 법 15           |
| 44   | MANUAL_IMG15         | 만드는 법 이미지 15    |
| 45   | MANUAL16             | 만드는 법 16           |
| 46   | MANUAL_IMG16         | 만드는 법 이미지 16    |
| 47   | MANUAL17             | 만드는 법 17           |
| 48   | MANUAL_IMG17         | 만드는 법 이미지 17    |
| 49   | MANUAL18             | 만드는 법 18           |
| 50   | MANUAL_IMG18         | 만드는 법 이미지 18    |
| 51   | MANUAL19             | 만드는 법 19           |
| 52   | MANUAL_IMG19         | 만드는 법 이미지 19    |
| 53   | MANUAL20             | 만드는 법 20           |
| 54   | MANUAL_IMG20         | 만드는 법 이미지 20    |
| 55   | RCP_NA_TIP           | 저감 조리법 TIP        |

# 응답 코드

| 코드     | 설명                          |
|----------|-------------------------------|
| INFO-000 | 정상 처리되었습니다.            |
| ERROR-300| 필수 값이 누락되어 있습니다. 요청인자를 참고하십시오. |
| INFO-100 | 인증키가 유효하지 않습니다. 인증키가 없는 경우, 홈페이지에서 인증키를 신청하십시오. |
| ERROR-301| 파일타입 값이 누락 혹은 유효하지 않습니다. 요청인자 중 TYPE을 확인하십시오. |
| ERROR-310| 해당하는 서비스를 찾을 수 없습니다. 요청인자 중 SERVICE를 확인하십시오. |
| ERROR-331| 요청시작위치 값을 확인하십시오. 요청인자 중 START_INDEX를 확인하십시오. |
| ERROR-332| 요청종료위치 값을 확인하십시오. 요청인자 중 END_INDEX값을 확인하십시오. |
| ERROR-334| 종료위치보다 시작위치가 더 큽니다. 요청시작조회건수는 정수를 입력하세요. |
| ERROR-336| 데이터요청은 한번에 최대 1000건을 넘을 수 없습니다. |
| ERROR-500| 서버오류입니다.                  |
| ERROR-601| SQL 문장 오류입니다.             |
| INFO-200 | 해당하는 데이터가 없습니다.      |
| INFO-300 | 유효 호출건수를 이미 초과하셨습니다. |
| INFO-400 | 권한이 없습니다. 관리자에게 문의하십시오. |


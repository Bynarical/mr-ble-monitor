# MR BLE Monitor — 웹 페이지 / web page

**https://bynarical.github.io/mr-ble-monitor/**

MR TX/RX·HF TX 보드(MR Link 펌웨어)를 블루투스로 읽어 값과 그래프를 보여 주는 MR BLE Monitor의 웹 페이지판임.
이 저장소에는 빌드된 페이지만 있음(소스와 PC·안드로이드 앱은 사내 보관).

- 쓸 수 있는 브라우저: Windows·macOS의 **Chrome·Edge**, Android의 **Chrome**, 아이폰·아이패드는 **Bluefy** 브라우저(App Store 무료 앱).
  Safari·Firefox, 아이폰의 Chrome은 Web Bluetooth를 지원하지 않음.
- 연결은 블루투스만 씀. https 페이지라 보드의 Wi-Fi(http) 주소로는 접속하지 않음.
- 주소 뒤에 `?sim`을 붙이면 가상 보드로 화면을 미리 볼 수 있음. `?lang=ko` / `?lang=en`으로 언어를 고름.
- 페이지는 브라우저 안에서만 동작함. 읽은 값은 어디로도 보내지 않고, 설정은 이 브라우저에만 저장함. CSV는 내려받기로 저장함.

---

The web page edition of MR BLE Monitor: reads MR TX/RX and HF TX boards (MR Link firmware) over Bluetooth and shows values and charts.
This repository holds the built page only.

- Browsers: **Chrome or Edge** on Windows and macOS, **Chrome** on Android; **Bluefy** (free on the App Store) on iPhone and iPad.
  Safari, Firefox and Chrome on iPhone have no Web Bluetooth.
- Bluetooth only: an https page does not reach a board's Wi-Fi (http) address.
- Add `?sim` to the address for simulated boards, `?lang=en` / `?lang=ko` to pick the language.
- Everything runs in the browser. Readings are sent nowhere, settings stay in this browser, CSV files are downloads.

Third-party: uPlot (MIT, see THIRD_PARTY_NOTICES.txt), Pretendard font (SIL OFL 1.1, fonts/LICENSE-Pretendard.txt).

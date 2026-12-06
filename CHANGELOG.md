## 2026-12-06
- **SDK 최신화**: Flutter `3.50.1` / Dart `3.14.0` (`sdk: ^3.14.0`) 기준으로 프로젝트 업그레이드
- **주요 패키지 업데이트 (`pubspec.yaml`)**:
  - `cupertino_icons`: `^1.0.8` -> `^2.0.0`
  - `firebase_core`: `^3.13.1` -> `^5.2.0`
  - `firebase_auth`: `^5.5.4` -> `^7.1.0`
  - `firebase_database`: `^11.3.6` -> `^13.1.0`
  - `flutter_lints`: `^4.0.0` -> `^6.0.0`
- **코드 마이그레이션 및 린트 정리**:
  - Dart 3.14 `strict_top_level_inference` 대응(누락된 메서드 반환 타입 명시)
  - 미사용 import(`dart:async`), 미사용 지역 변수(`result`), 미사용 파라미터(`super.key`) 제거
  - `print` 호출을 `debugPrint`로 변경, `use_build_context_synchronously` 경고 수정(`context.mounted` -> `mounted`)
  - `lib/model/problem.dart`의 `package:flutter/cupertino.dart` import를 `package:flutter/widgets.dart`로 정리
  - `analysis_options.yaml`에 빌드 및 플랫폼 디렉터리 제외 규칙 반영
- **플랫폼 설정 업데이트**:
  - **Android**: Gradle `8.12` -> `9.5.0`, AGP `8.7.3` -> `9.3.1`, Kotlin `2.1.0` -> `2.4.20`, Java/JVM 타깃 `11` -> `17`, AGP 9 내장 Kotlin 적용(`id("kotlin-android")` 제거 및 `kotlin { compilerOptions { jvmTarget = JvmTarget.JVM_17 } }`), `minSdk = flutter.minSdkVersion` (24) 적용
  - **iOS**: `ios/Podfile` 플랫폼 버전을 `platform :ios, '15.0'`으로 업데이트 (Firebase 5.x 호환)
- **정적 분석 결과 (`flutter analyze`)**:
  - 에러 0건, 경고 0건 (Flutter 3.47+ `package:flutter/material.dart` deprecation 안내 `info` 6건만 남음)

## 2025-05-31
- 의존성 업데이트
- Flutter Stable (3.32.1) 기준 빌드 확인 

## 2024-09-14
- 의존성 업데이트
- Flutter Stable 3.24.3 기준

## 2024-06-03
- 의존성 업데이트
- flutterfire_cli 1.0.0
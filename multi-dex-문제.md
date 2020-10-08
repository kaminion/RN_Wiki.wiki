D8: Cannot fit requested classes in a single dex file (# fields: 66549 > 65536)

해당 에러 문구 이슈도 포함

경로 : project/app/build.gradle

defaultConfig {
    ...

    multiDexEnabled true
}
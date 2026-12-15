# golang-module

![Go](https://img.shields.io/badge/Go-1.21-00ADD8?style=flat-square&logo=go&logoColor=white)
![Release](https://img.shields.io/badge/release-v1.2.0-blue?style=flat-square)

A reusable helper library for Go REST API projects. It bundles the utilities I kept rewriting across projects: input validation, password hashing, JWT, GORM pagination and filtering, Echo JSON responses, and time helpers.

It is used in [school-app](https://github.com/rahmathidayat72/school-app).

## Installation

```bash
go get github.com/rahmathidayat72/golang-module@v1.2.0
```

```go
import golangmodule "github.com/rahmathidayat72/golang-module"
```

## Quick example

```go
// Validate input
if err := golangmodule.ValidasiEmail("user@mail.com"); err != nil {
    return err
}

// Hash and check a password (bcrypt)
hashed, err := golangmodule.HashPassword("s3cret-pass")
err = golangmodule.ComparePassword(hashed, "s3cret-pass")

// Build pagination from query params
page, err := golangmodule.BuildPagination(c.QueryParam("per_page"), c.QueryParam("page"))
```

> JWT helpers read the signing key from the `JWT_SECRET` environment variable.

## What's inside

| Area | File | Functions |
|---|---|---|
| Validation | `validation.go` | `ValidasiRequired`, `ValidasiEmail`, `ValidasiPhoneNumber`, `InputCombinationPassword`, `ValidasiURL`, `ImageFormatValidation`, `ValidasiFormatFileOffice`, `ValidasiFormatVideo`, `ValidasiFormatAudio`, `DateFormatValidation`, `ValidateCurrentDateFormat`, `GenerateUUIDV4` |
| Hashing | `hash.go` | `HashPassword`, `ComparePassword` (bcrypt), `HashSHA256`, `HashSHA384`, `HashSHA512` |
| JWT | `jwt.go` | `Sign`, `VerifyToken`, `VerifyTokenHeader`, `DecodeToken`, `GetTokenFromAuthorizationHeader` |
| Pagination & query (GORM) | `pagination.go` | `BuildPagination`, `ApplySort`, `ApplyFilters`, `ApplyDynamicSearch`, `CountTotalData`, `CountFilteredData`, `CountCurrentPageRange` |
| HTTP response (Echo) | `response.go` | `BuildResponse` |
| Time | `time.go` | `FormatTimeToDate`, `ReadingTime`, `RangeHour`, `RangeDate`, `RangeWeek`, `RangeMonth`, `StringToTimestamp`, `StringToDate`, `TimestampToString`, `TimestampAdd`, `StringToPtrTime` |
| Math | `calculate.go` | `CalculatePercentageInt`, `CalculatePercentageString` |
| Debug | `pretty_print.go` | `PrettyPrint` |

## Dependencies

[GORM](https://gorm.io), [Echo v4](https://echo.labstack.com), [golang-jwt v4](https://github.com/golang-jwt/jwt), [logrus](https://github.com/sirupsen/logrus), and `golang.org/x/crypto`.

---

## 🇮🇩 Ringkasan

Library helper Go yang bisa dipakai ulang di proyek REST API: validasi input, hashing password (bcrypt), JWT, pagination dan filter untuk GORM, response JSON untuk Echo, serta helper waktu. Pasang dengan `go get github.com/rahmathidayat72/golang-module@v1.2.0`. Helper JWT membaca kunci dari environment variable `JWT_SECRET`.

# Complete Exception Handling for Spring Boot Authentication System

## Table of Contents
1. [Global Exception Handler](#global-exception-handler)
2. [Custom Exception Classes](#custom-exception-classes)
3. [Security Exception Handling](#security-exception-handling)
4. [Service Layer Exception Handling](#service-layer-exception-handling)
5. [Controller Exception Handling](#controller-exception-handling)
6. [Database Exception Handling](#database-exception-handling)
7. [Validation Exception Handling](#validation-exception-handling)
8. [JWT Exception Handling](#jwt-exception-handling)

---

## 1. Custom Exception Classes

### ErrorCode Enum
```java
package com.example.prescreening.exception;

import org.springframework.http.HttpStatus;

public enum ErrorCode {
    // Authentication Errors
    INVALID_CREDENTIALS("AUTH_001", "Invalid username or password", HttpStatus.UNAUTHORIZED),
    USER_NOT_FOUND("AUTH_002", "User not found", HttpStatus.NOT_FOUND),
    USER_DISABLED("AUTH_003", "User account is disabled", HttpStatus.FORBIDDEN),
    USER_LOCKED("AUTH_004", "User account is locked", HttpStatus.FORBIDDEN),
    TOKEN_EXPIRED("AUTH_005", "Token has expired", HttpStatus.UNAUTHORIZED),
    TOKEN_INVALID("AUTH_006", "Invalid token", HttpStatus.UNAUTHORIZED),
    ACCESS_DENIED("AUTH_007", "Access denied", HttpStatus.FORBIDDEN),
    INSUFFICIENT_PRIVILEGES("AUTH_008", "Insufficient privileges", HttpStatus.FORBIDDEN),
    
    // User Management Errors
    USERNAME_ALREADY_EXISTS("USER_001", "Username already exists", HttpStatus.CONFLICT),
    EMAIL_ALREADY_EXISTS("USER_002", "Email already exists", HttpStatus.CONFLICT),
    INVALID_USER_STATUS("USER_003", "Invalid user status", HttpStatus.BAD_REQUEST),
    USER_REGISTRATION_FAILED("USER_004", "User registration failed", HttpStatus.INTERNAL_SERVER_ERROR),
    
    // Registration Request Errors
    REQUEST_NOT_FOUND("REQ_001", "Registration request not found", HttpStatus.NOT_FOUND),
    REQUEST_ALREADY_PROCESSED("REQ_002", "Registration request already processed", HttpStatus.CONFLICT),
    REQUEST_PROCESSING_FAILED("REQ_003", "Failed to process registration request", HttpStatus.INTERNAL_SERVER_ERROR),
    
    // Role Management Errors
    ROLE_NOT_FOUND("ROLE_001", "Role not found", HttpStatus.NOT_FOUND),
    INVALID_ROLE("ROLE_002", "Invalid role specified", HttpStatus.BAD_REQUEST),
    
    // Database Errors
    DATABASE_CONNECTION_ERROR("DB_001", "Database connection error", HttpStatus.INTERNAL_SERVER_ERROR),
    DATA_INTEGRITY_VIOLATION("DB_002", "Data integrity violation", HttpStatus.CONFLICT),
    CONSTRAINT_VIOLATION("DB_003", "Database constraint violation", HttpStatus.CONFLICT),
    
    // Validation Errors
    VALIDATION_FAILED("VAL_001", "Validation failed", HttpStatus.BAD_REQUEST),
    INVALID_INPUT("VAL_002", "Invalid input provided", HttpStatus.BAD_REQUEST),
    MISSING_REQUIRED_FIELD("VAL_003", "Missing required field", HttpStatus.BAD_REQUEST),
    
    // General Errors
    INTERNAL_SERVER_ERROR("GEN_001", "Internal server error", HttpStatus.INTERNAL_SERVER_ERROR),
    SERVICE_UNAVAILABLE("GEN_002", "Service temporarily unavailable", HttpStatus.SERVICE_UNAVAILABLE),
    RESOURCE_NOT_FOUND("GEN_003", "Resource not found", HttpStatus.NOT_FOUND);

    private final String code;
    private final String message;
    private final HttpStatus httpStatus;

    ErrorCode(String code, String message, HttpStatus httpStatus) {
        this.code = code;
        this.message = message;
        this.httpStatus = httpStatus;
    }

    public String getCode() {
        return code;
    }

    public String getMessage() {
        return message;
    }

    public HttpStatus getHttpStatus() {
        return httpStatus;
    }
}
```

### Base Custom Exception
```java
package com.example.prescreening.exception;

public class BaseException extends RuntimeException {
    private final ErrorCode errorCode;
    private final Object[] args;

    public BaseException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
        this.args = null;
    }

    public BaseException(ErrorCode errorCode, String customMessage) {
        super(customMessage);
        this.errorCode = errorCode;
        this.args = null;
    }

    public BaseException(ErrorCode errorCode, Object... args) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
        this.args = args;
    }

    public BaseException(ErrorCode errorCode, Throwable cause) {
        super(errorCode.getMessage(), cause);
        this.errorCode = errorCode;
        this.args = null;
    }

    public ErrorCode getErrorCode() {
        return errorCode;
    }

    public Object[] getArgs() {
        return args;
    }
}
```

### Specific Exception Classes
```java
package com.example.prescreening.exception;

// Authentication Exceptions
public class AuthenticationFailedException extends BaseException {
    public AuthenticationFailedException() {
        super(ErrorCode.INVALID_CREDENTIALS);
    }
    
    public AuthenticationFailedException(String message) {
        super(ErrorCode.INVALID_CREDENTIALS, message);
    }
}

public class UserNotFoundException extends BaseException {
    public UserNotFoundException(String identifier) {
        super(ErrorCode.USER_NOT_FOUND, "User not found: " + identifier);
    }
}

public class UserDisabledException extends BaseException {
    public UserDisabledException(String username) {
        super(ErrorCode.USER_DISABLED, "User account disabled: " + username);
    }
}

public class TokenExpiredException extends BaseException {
    public TokenExpiredException() {
        super(ErrorCode.TOKEN_EXPIRED);
    }
}

public class InvalidTokenException extends BaseException {
    public InvalidTokenException(String message) {
        super(ErrorCode.TOKEN_INVALID, message);
    }
}

// User Management Exceptions
public class UsernameAlreadyExistsException extends BaseException {
    public UsernameAlreadyExistsException(String username) {
        super(ErrorCode.USERNAME_ALREADY_EXISTS, "Username already exists: " + username);
    }
}

public class EmailAlreadyExistsException extends BaseException {
    public EmailAlreadyExistsException(String email) {
        super(ErrorCode.EMAIL_ALREADY_EXISTS, "Email already exists: " + email);
    }
}

public class InvalidUserStatusException extends BaseException {
    public InvalidUserStatusException(String status) {
        super(ErrorCode.INVALID_USER_STATUS, "Invalid user status: " + status);
    }
}

// Registration Request Exceptions
public class RegistrationRequestNotFoundException extends BaseException {
    public RegistrationRequestNotFoundException(Long requestId) {
        super(ErrorCode.REQUEST_NOT_FOUND, "Registration request not found: " + requestId);
    }
}

public class RequestAlreadyProcessedException extends BaseException {
    public RequestAlreadyProcessedException(Long requestId) {
        super(ErrorCode.REQUEST_ALREADY_PROCESSED, "Request already processed: " + requestId);
    }
}

// Role Management Exceptions
public class RoleNotFoundException extends BaseException {
    public RoleNotFoundException(String roleName) {
        super(ErrorCode.ROLE_NOT_FOUND, "Role not found: " + roleName);
    }
}

// Database Exceptions
public class DatabaseOperationException extends BaseException {
    public DatabaseOperationException(String operation, Throwable cause) {
        super(ErrorCode.DATABASE_CONNECTION_ERROR, "Database operation failed: " + operation);
    }
}

// Validation Exceptions
public class ValidationException extends BaseException {
    public ValidationException(String field, String message) {
        super(ErrorCode.VALIDATION_FAILED, "Validation failed for field '" + field + "': " + message);
    }
}
```

---

## 2. Error Response DTOs

### ApiError Response
```java
package com.example.prescreening.dto;

import com.fasterxml.jackson.annotation.JsonFormat;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;
import java.util.List;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ApiError {
    
    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss")
    private LocalDateTime timestamp;
    
    private String errorCode;
    private String message;
    private String path;
    private int status;
    private String error;
    private List<ValidationError> validationErrors;
    private String traceId; // For tracking across services
    
    public ApiError(String errorCode, String message, int status) {
        this.timestamp = LocalDateTime.now();
        this.errorCode = errorCode;
        this.message = message;
        this.status = status;
    }
    
    public ApiError(String errorCode, String message, String path, int status, String error) {
        this.timestamp = LocalDateTime.now();
        this.errorCode = errorCode;
        this.message = message;
        this.path = path;
        this.status = status;
        this.error = error;
    }
}
```

### Validation Error
```java
package com.example.prescreening.dto;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class ValidationError {
    private String field;
    private String message;
    private Object rejectedValue;
}
```

---

## 3. Global Exception Handler

```java
package com.example.prescreening.exception;

import com.example.prescreening.dto.ApiError;
import com.example.prescreening.dto.ValidationError;
import io.jsonwebtoken.ExpiredJwtException;
import io.jsonwebtoken.JwtException;
import io.jsonwebtoken.MalformedJwtException;
import io.jsonwebtoken.SignatureException;
import lombok.extern.slf4j.Slf4j;
import org.springframework.dao.DataAccessException;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.authentication.*;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.validation.BindException;
import org.springframework.validation.FieldError;
import org.springframework.web.HttpRequestMethodNotSupportedException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.MissingServletRequestParameterException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;

import javax.servlet.http.HttpServletRequest;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    // =================== Custom Application Exceptions ===================
    
    @ExceptionHandler(BaseException.class)
    public ResponseEntity<ApiError> handleBaseException(BaseException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Base exception occurred. TraceId: {}, Error: {}, Message: {}", 
                 traceId, ex.getErrorCode().getCode(), ex.getMessage(), ex);
        
        ApiError apiError = ApiError.builder()
                .timestamp(java.time.LocalDateTime.now())
                .errorCode(ex.getErrorCode().getCode())
                .message(ex.getMessage())
                .path(request.getRequestURI())
                .status(ex.getErrorCode().getHttpStatus().value())
                .error(ex.getErrorCode().getHttpStatus().getReasonPhrase())
                .traceId(traceId)
                .build();
        
        return new ResponseEntity<>(apiError, ex.getErrorCode().getHttpStatus());
    }

    // =================== Spring Security Exceptions ===================
    
    @ExceptionHandler(AuthenticationException.class)
    public ResponseEntity<ApiError> handleAuthenticationException(AuthenticationException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Authentication exception occurred. TraceId: {}, Message: {}", traceId, ex.getMessage(), ex);
        
        ApiError apiError = createApiError(
            ErrorCode.INVALID_CREDENTIALS.getCode(),
            "Authentication failed: " + ex.getMessage(),
            request.getRequestURI(),
            HttpStatus.UNAUTHORIZED,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.UNAUTHORIZED);
    }
    
    @ExceptionHandler(BadCredentialsException.class)
    public ResponseEntity<ApiError> handleBadCredentialsException(BadCredentialsException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Bad credentials exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.INVALID_CREDENTIALS.getCode(),
            "Invalid username or password",
            request.getRequestURI(),
            HttpStatus.UNAUTHORIZED,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.UNAUTHORIZED);
    }
    
    @ExceptionHandler(UsernameNotFoundException.class)
    public ResponseEntity<ApiError> handleUsernameNotFoundException(UsernameNotFoundException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Username not found exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.USER_NOT_FOUND.getCode(),
            "User not found",
            request.getRequestURI(),
            HttpStatus.NOT_FOUND,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.NOT_FOUND);
    }
    
    @ExceptionHandler(DisabledException.class)
    public ResponseEntity<ApiError> handleDisabledException(DisabledException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Disabled user exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.USER_DISABLED.getCode(),
            "User account is disabled",
            request.getRequestURI(),
            HttpStatus.FORBIDDEN,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.FORBIDDEN);
    }
    
    @ExceptionHandler(LockedException.class)
    public ResponseEntity<ApiError> handleLockedException(LockedException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Locked user exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.USER_LOCKED.getCode(),
            "User account is locked",
            request.getRequestURI(),
            HttpStatus.FORBIDDEN,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.FORBIDDEN);
    }
    
    @ExceptionHandler(AccountExpiredException.class)
    public ResponseEntity<ApiError> handleAccountExpiredException(AccountExpiredException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Account expired exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.USER_DISABLED.getCode(),
            "User account has expired",
            request.getRequestURI(),
            HttpStatus.FORBIDDEN,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.FORBIDDEN);
    }
    
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ApiError> handleAccessDeniedException(AccessDeniedException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Access denied exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.ACCESS_DENIED.getCode(),
            "Access denied: Insufficient privileges",
            request.getRequestURI(),
            HttpStatus.FORBIDDEN,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.FORBIDDEN);
    }

    // =================== JWT Exceptions ===================
    
    @ExceptionHandler(ExpiredJwtException.class)
    public ResponseEntity<ApiError> handleExpiredJwtException(ExpiredJwtException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("JWT expired exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.TOKEN_EXPIRED.getCode(),
            "JWT token has expired",
            request.getRequestURI(),
            HttpStatus.UNAUTHORIZED,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.UNAUTHORIZED);
    }
    
    @ExceptionHandler(MalformedJwtException.class)
    public ResponseEntity<ApiError> handleMalformedJwtException(MalformedJwtException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Malformed JWT exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.TOKEN_INVALID.getCode(),
            "Invalid JWT token format",
            request.getRequestURI(),
            HttpStatus.UNAUTHORIZED,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.UNAUTHORIZED);
    }
    
    @ExceptionHandler(SignatureException.class)
    public ResponseEntity<ApiError> handleSignatureException(SignatureException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("JWT signature exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.TOKEN_INVALID.getCode(),
            "Invalid JWT token signature",
            request.getRequestURI(),
            HttpStatus.UNAUTHORIZED,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.UNAUTHORIZED);
    }
    
    @ExceptionHandler(JwtException.class)
    public ResponseEntity<ApiError> handleJwtException(JwtException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("JWT exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.TOKEN_INVALID.getCode(),
            "JWT token processing error: " + ex.getMessage(),
            request.getRequestURI(),
            HttpStatus.UNAUTHORIZED,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.UNAUTHORIZED);
    }

    // =================== Validation Exceptions ===================
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleMethodArgumentNotValidException(
            MethodArgumentNotValidException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Validation exception. TraceId: {}", traceId, ex);
        
        List<ValidationError> validationErrors = new ArrayList<>();
        ex.getBindingResult().getAllErrors().forEach((error) -> {
            String fieldName = ((FieldError) error).getField();
            String errorMessage = error.getDefaultMessage();
            Object rejectedValue = ((FieldError) error).getRejectedValue();
            validationErrors.add(new ValidationError(fieldName, errorMessage, rejectedValue));
        });
        
        ApiError apiError = createApiError(
            ErrorCode.VALIDATION_FAILED.getCode(),
            "Validation failed",
            request.getRequestURI(),
            HttpStatus.BAD_REQUEST,
            traceId
        );
        apiError.setValidationErrors(validationErrors);
        
        return new ResponseEntity<>(apiError, HttpStatus.BAD_REQUEST);
    }
    
    @ExceptionHandler(BindException.class)
    public ResponseEntity<ApiError> handleBindException(BindException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Bind exception. TraceId: {}", traceId, ex);
        
        List<ValidationError> validationErrors = new ArrayList<>();
        ex.getBindingResult().getAllErrors().forEach((error) -> {
            String fieldName = ((FieldError) error).getField();
            String errorMessage = error.getDefaultMessage();
            Object rejectedValue = ((FieldError) error).getRejectedValue();
            validationErrors.add(new ValidationError(fieldName, errorMessage, rejectedValue));
        });
        
        ApiError apiError = createApiError(
            ErrorCode.VALIDATION_FAILED.getCode(),
            "Binding validation failed",
            request.getRequestURI(),
            HttpStatus.BAD_REQUEST,
            traceId
        );
        apiError.setValidationErrors(validationErrors);
        
        return new ResponseEntity<>(apiError, HttpStatus.BAD_REQUEST);
    }

    // =================== Database Exceptions ===================
    
    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ApiError> handleDataIntegrityViolationException(
            DataIntegrityViolationException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Data integrity violation. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.DATA_INTEGRITY_VIOLATION.getCode(),
            "Data integrity violation: " + getRootCauseMessage(ex),
            request.getRequestURI(),
            HttpStatus.CONFLICT,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.CONFLICT);
    }
    
    @ExceptionHandler(DataAccessException.class)
    public ResponseEntity<ApiError> handleDataAccessException(DataAccessException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Database access exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.DATABASE_CONNECTION_ERROR.getCode(),
            "Database operation failed",
            request.getRequestURI(),
            HttpStatus.INTERNAL_SERVER_ERROR,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.INTERNAL_SERVER_ERROR);
    }
    
    @ExceptionHandler(SQLException.class)
    public ResponseEntity<ApiError> handleSQLException(SQLException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("SQL exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.DATABASE_CONNECTION_ERROR.getCode(),
            "Database SQL error occurred",
            request.getRequestURI(),
            HttpStatus.INTERNAL_SERVER_ERROR,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.INTERNAL_SERVER_ERROR);
    }

    // =================== HTTP Request Exceptions ===================
    
    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    public ResponseEntity<ApiError> handleMethodNotSupportedException(
            HttpRequestMethodNotSupportedException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Method not supported exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            "HTTP_001",
            "HTTP method '" + ex.getMethod() + "' not supported",
            request.getRequestURI(),
            HttpStatus.METHOD_NOT_ALLOWED,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.METHOD_NOT_ALLOWED);
    }
    
    @ExceptionHandler(MissingServletRequestParameterException.class)
    public ResponseEntity<ApiError> handleMissingServletRequestParameterException(
            MissingServletRequestParameterException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Missing request parameter exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.MISSING_REQUIRED_FIELD.getCode(),
            "Missing required parameter: " + ex.getParameterName(),
            request.getRequestURI(),
            HttpStatus.BAD_REQUEST,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.BAD_REQUEST);
    }
    
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<ApiError> handleMethodArgumentTypeMismatchException(
            MethodArgumentTypeMismatchException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Method argument type mismatch exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.INVALID_INPUT.getCode(),
            "Invalid value '" + ex.getValue() + "' for parameter '" + ex.getName() + "'",
            request.getRequestURI(),
            HttpStatus.BAD_REQUEST,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.BAD_REQUEST);
    }
    
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<ApiError> handleHttpMessageNotReadableException(
            HttpMessageNotReadableException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("HTTP message not readable exception. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.INVALID_INPUT.getCode(),
            "Invalid JSON format or malformed request body",
            request.getRequestURI(),
            HttpStatus.BAD_REQUEST,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.BAD_REQUEST);
    }

    // =================== Generic Exception Handler ===================
    
    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<ApiError> handleRuntimeException(RuntimeException ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Runtime exception occurred. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.INTERNAL_SERVER_ERROR.getCode(),
            "An unexpected error occurred",
            request.getRequestURI(),
            HttpStatus.INTERNAL_SERVER_ERROR,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.INTERNAL_SERVER_ERROR);
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleGenericException(Exception ex, HttpServletRequest request) {
        String traceId = generateTraceId();
        log.error("Unexpected exception occurred. TraceId: {}", traceId, ex);
        
        ApiError apiError = createApiError(
            ErrorCode.INTERNAL_SERVER_ERROR.getCode(),
            "An unexpected error occurred",
            request.getRequestURI(),
            HttpStatus.INTERNAL_SERVER_ERROR,
            traceId
        );
        
        return new ResponseEntity<>(apiError, HttpStatus.INTERNAL_SERVER_ERROR);
    }

    // =================== Helper Methods ===================
    
    private ApiError createApiError(String errorCode, String message, String path, 
                                   HttpStatus status, String traceId) {
        return ApiError.builder()
                .timestamp(java.time.LocalDateTime.now())
                .errorCode(errorCode)
                .message(message)
                .path(path)
                .status(status.value())
                .error(status.getReasonPhrase())
                .traceId(traceId)
                .build();
    }
    
    private String generateTraceId() {
        return UUID.randomUUID().toString().substring(0, 8);
    }
    
    private String getRootCauseMessage(Throwable ex) {
        Throwable rootCause = ex;
        while (rootCause.getCause() != null) {
            rootCause = rootCause.getCause();
        }
        return rootCause.getMessage();
    }
}
```

---

## 4. Security Exception Configuration

### Custom Authentication Entry Point
```java
package com.example.prescreening.security;

import com.example.prescreening.dto.ApiError;
import com.example.prescreening.exception.ErrorCode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.MediaType;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.stereotype.Component;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.time.LocalDateTime;

@Component
@RequiredArgsConstructor
@Slf4j
public class CustomAuthenticationEntryPoint implements AuthenticationEntryPoint {
    
    private final ObjectMapper objectMapper;

    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response,
                        AuthenticationException authException) throws IOException {
        
        log.error("Authentication error occurred: {}", authException.getMessage());
        
        ApiError apiError = ApiError.builder()
                .timestamp(LocalDateTime.now())
                .errorCode(ErrorCode.INVALID_CREDENTIALS.getCode())
                .message("Authentication failed: " + authException.getMessage())
                .path(request.getRequestURI())
                .status(HttpServletResponse.SC_UNAUTHORIZED)
                .error("Unauthorized")
                .build();
        
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.getWriter().write(objectMapper.writeValueAsString(apiError));
    }
}
```

### Custom Access Denied Handler
```java
package com.example.prescreening.security;

import com.example.prescreening.dto.ApiError;
import com.example.prescreening.exception.ErrorCode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.MediaType;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.stereotype.Component;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.time.LocalDateTime;

@Component
@RequiredArgsConstructor
@Slf4j
public class CustomAccessDeniedHandler implements AccessDeniedHandler {
    
    private final ObjectMapper objectMapper;

    @Override
    public void handle(HttpServletRequest request, HttpServletResponse response,
                      AccessDeniedException accessDeniedException) throws IOException {
        
        log.error("Access denied error occurred: {}", accessDeniedException.getMessage());
        
        ApiError apiError = ApiError.builder()
                .timestamp(LocalDateTime.now())
                .errorCode(ErrorCode.ACCESS_DENIED.getCode())
                .message("Access denied: " + accessDeniedException.getMessage())
                .path(request.getRequestURI())
                .status(HttpServletResponse.SC_FORBIDDEN)
                .error("Forbidden")
                .build();
        
        response.setStatus(HttpServletResponse.SC_FORBIDDEN);
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.getWriter().write(objectMapper.writeValueAsString(apiError));
    }
}
```

---

## 5. Service Layer Exception Handling

### Updated UserService with Exception Handling
```java
package com.example.prescreening.service;

import com.example.prescreening.dto.UserDto;
import com.example.prescreening.entity.Role;
import com.example.prescreening.entity.User;
import com.example.prescreening.enums.UserRole;
import com.example.prescreening.enums.UserStatus;
import com.example.prescreening.exception.*;
import com.example.prescreening.repository.RoleRepository;
import com.example.prescreening.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional; 

import java.util.List;
import java.util.Set;
import java.util.stream.Collectors;

@Service
@RequiredArgsConstructor
@Transactional
@Slf4j
public class UserService {
    
    private final UserRepository userRepository;
    private final RoleRepository roleRepository;
    private final PasswordEncoder passwordEncoder;
    
    @Transactional(readOnly = true)
    public List<UserDto> getAllUsers() {
        try {
            log.info("Retrieving all users");
            return userRepository.findAllWithRoles().stream()
                    .map(this::convertToDto)
                    .collect(Collectors.toList());
        } catch (Exception e) {
            log.error("Error retrieving all users", e);
            throw new BaseException(ErrorCode.INTERNAL_SERVER_ERROR, "Failed to retrieve users");
        }
    }
    
    @Transactional(readOnly = true)
    public List<UserDto> getUsersByStatus(UserStatus status) {
        try {
            log.info("Retrieving users by status: {}", status);
            return userRepository.findByStatusWithRoles(status).stream()
                    .map(this::convertToDto)
                    .collect(Collectors.toList());
        } catch (Exception e) {
            log.error("Error retrieving users by status: {}", status, e);
            throw new BaseException(ErrorCode.INTERNAL_SERVER_ERROR, "Failed to retrieve users by status");
        }
    }
    
    @Transactional(readOnly = true)
    public UserDto getUserById(Long id) {
        try {
            log.info("Retrieving user by id: {}", id);
            User user = userRepository.findByIdWithRoles(id)
                    .orElseThrow(() -> new UserNotFoundException("User with id: " + id));
            return convertToDto(user);
        } catch (UserNotFoundException e) {
            throw e; // Re-throw custom exception
        } catch (Exception e) {
            log.error("Error retrieving user by id: {}", id, e);
            throw new BaseException(ErrorCode.INTERNAL_SERVER_ERROR, "Failed to retrieve user");
        }
    }
    
    @Transactional
    public UserDto updateUserStatus(Long userId, UserStatus status) {
        try {
            log.info("Updating user status. UserId: {}, Status: {}", userId, status);
            
            User user = userRepository.findByIdWithRoles(userId)
                    .orElseThrow(() -> new UserNotFoundException("User with id: " + userId));
            
            // Validate status transition
            if (status == null) {
                throw new InvalidUserStatusException("Status cannot be null");
            }
            
            user.setStatus(status);
            User savedUser = userRepository.save(user);
            
            log.info("User status updated successfully. UserId: {}, New Status: {}", userId, status);
            return convertToDto(savedUser);
            
        } catch (UserNotFoundException | InvalidUserStatusException e) {
            throw e; // Re-throw custom exceptions
        } catch (DataIntegrityViolationException e) {
            log.error("Data integrity violation while updating user status", e);
            throw new DatabaseOperationException("update user status", e);
        } catch (Exception e) {
            log.error("Error updating user status. UserId: {}", userId, e);
            throw new BaseException(ErrorCode.INTERNAL_SERVER_ERROR, "Failed to update user status");
        }
    }
    
    @Transactional
    public User createUser(String username, String email, String password, 
                          String firstName, String lastName, UserRole userRole) {
        try {
            log.info("Creating new user. Username: {}, Email: {}, Role: {}", username, email, userRole);
            
            // Check if username already exists
            if (userRepository.existsByUsername(username)) {
                throw new UsernameAlreadyExistsException(username);
            }
            
            // Check if email already exists
            if (userRepository.existsByEmail(email)) {
                throw new EmailAlreadyExistsException(email);
            }
            
            // Get role
            Role role = roleRepository.findByName(userRole)
                    .orElseThrow(() -> new RoleNotFoundException(userRole.toString()));
            
            User user = User.builder()
                    .username(username)
                    .email(email)
                    .password(passwordEncoder.encode(password))
                    .firstName(firstName)
                    .lastName(lastName)
                    .status(UserStatus.APPROVED)
                    .roles(Set.of(role))
                    .build();
            
            User savedUser = userRepository.save(user);
            log.info("User created successfully. UserId: {}", savedUser.getId());
            
            return savedUser;
            
        } catch (UsernameAlreadyExistsException | EmailAlreadyExistsException | RoleNotFoundException e) {
            throw e; // Re-throw custom exceptions
        } catch (DataIntegrityViolationException e) {
            log.error("Data integrity violation while creating user", e);
            
            // Check specific constraint violations
            String message = e.getMessage().toLowerCase();
            if (message.contains("username")) {
                throw new UsernameAlreadyExistsException(username);
            } else if (message.contains("email")) {
                throw new EmailAlreadyExistsException(email);
            } else {
                throw new DatabaseOperationException("create user", e);
            }
        } catch (Exception e) {
            log.error("Error creating user. Username: {}", username, e);
            throw new BaseException(ErrorCode.USER_REGISTRATION_FAILED, "Failed to create user");
        }
    }
    
    @Transactional(readOnly = true)
    public boolean existsByUsername(String username) {
        try {
            return userRepository.existsByUsername(username);
        } catch (Exception e) {
            log.error("Error checking username existence: {}", username, e);
            throw new BaseException(ErrorCode.INTERNAL_SERVER_ERROR, "Failed to check username availability");
        }
    }
    
    @Transactional(readOnly = true)
    public boolean existsByEmail(String email) {
        try {
            return userRepository.existsByEmail(email);
        } catch (Exception e) {
            log.error("Error checking email existence: {}", email, e);
            throw new BaseException(ErrorCode.INTERNAL_SERVER_ERROR, "Failed to check email availability");
        }
    }
    
    private UserDto convertToDto(User user) {
        try {
            UserDto dto = new UserDto();
            dto.setId(user.getId());
            dto.setUsername(user.getUsername());
            dto.setEmail(user.getEmail());
            dto.setFirstName(user.getFirstName());
            dto.setLastName(user.getLastName());
            dto.setStatus(user.getStatus());
            dto.setCreatedAt(user.getCreatedAt());
            dto.setUpdatedAt(user.getUpdatedAt());
            
            // Safe role conversion with null checks
            if (user.getRoles() != null) {
                dto.setRoles(user.getRoles().stream()
                        .map(Role::getName)
                        .collect(Collectors.toList()));
            } else {
                dto.setRoles(List.of());
            }
            
            return dto;
        } catch (Exception e) {
            log.error("Error converting user to DTO. UserId: {}", user.getId(), e);
            throw new BaseException(ErrorCode.INTERNAL_SERVER_ERROR, "Failed to convert user data");
        }
    }
}
```

### Updated UserRegistrationService with Exception Handling
```java
package com.example.prescreening.service;

import com.example.prescreening.dto.UserRegistrationDto;
import com.example.prescreening.entity.Role;
import com.example.prescreening.entity.User;
import com.example.prescreening.entity.UserRegistrationRequest;
import com.example.prescreening.enums.UserRole;
import com.example.prescreening.enums.UserStatus;
import com.example.prescreening.exception.*;
import com.example.prescreening.repository.RoleRepository;
import com.example.prescreening.repository.UserRegistrationRequestRepository;
import com.example.prescreening.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Set;

@Service
@RequiredArgsConstructor
@Transactional
@Slf4j
public class UserRegistrationService {
    
    private final UserRegistrationRequestRepository registrationRequestRepository;
    private final UserRepository userRepository;
    private final RoleRepository roleRepository;
    private final PasswordEncoder passwordEncoder;
    
    @Transactional
    public UserRegistrationRequest submitRegistrationRequest(UserRegistrationDto dto) {
        try {
            log.info("Submitting registration request for username: {}", dto.getUsername());
            
            // Check if username already exists in requests or users
            if (registrationRequestRepository.existsByUsername(dto.getUsername()) || 
                userRepository.existsByUsername(dto.getUsername())) {
                throw new UsernameAlreadyExistsException(dto.getUsername());
            }
            
            // Check if email already exists in requests or users
            if (registrationRequestRepository.existsByEmail(dto.getEmail()) || 
                userRepository.existsByEmail(dto.getEmail())) {
                throw new EmailAlreadyExistsException(dto.getEmail());
            }
            
            UserRegistrationRequest request = UserRegistrationRequest.builder()
                    .username(dto.getUsername())
                    .email(dto.getEmail())
                    .firstName(dto.getFirstName())
                    .lastName(dto.getLastName())
                    .password(passwordEncoder.encode(dto.getPassword()))
                    .status(UserStatus.PENDING)
                    .build();
            
            UserRegistrationRequest savedRequest = registrationRequestRepository.save(request);
            log.info("Registration request submitted successfully. RequestId: {}", savedRequest.getId());
            
            return savedRequest;
            
        } catch (UsernameAlreadyExistsException | EmailAlreadyExistsException e) {
            throw e; // Re-throw custom exceptions
        } catch (DataIntegrityViolationException e) {
            log.error("Data integrity violation during registration request submission", e);
            
            String message = e.getMessage().toLowerCase();
            if (message.contains("username")) {
                throw new UsernameAlreadyExistsException(dto.getUsername());
            } else if (message.contains("email")) {
                throw new EmailAlreadyExistsException(dto.getEmail());
            } else {
                throw new DatabaseOperationException("submit registration request", e);
            }
        } catch (Exception e) {
            log.error("Error submitting registration request for username: {}", dto.getUsername(), e);
            throw new BaseException(ErrorCode.USER_REGISTRATION_FAILED, "Failed to submit registration request");
        }
    }
    
    @Transactional(readOnly = true)
    public List<UserRegistrationRequest> getPendingRequests() {
        try {
            log.info("Retrieving pending registration requests");
            return registrationRequestRepository.findByStatusOrderByRequestedAtDesc(UserStatus.PENDING);
        } catch (Exception e) {
            log.error("Error retrieving pending registration requests", e);
            throw new BaseException(ErrorCode.INTERNAL_SERVER_ERROR, "Failed to retrieve pending requests");
        }
    }
    
    @Transactional
    public UserRegistrationRequest approveRequest(Long requestId, Long adminId, String comments) {
        try {
            log.info("Approving registration request. RequestId: {}, AdminId: {}", requestId, adminId);
            
            UserRegistrationRequest request = registrationRequestRepository.findById(requestId)
                    .orElseThrow(() -> new RegistrationRequestNotFoundException(requestId));
            
            if (request.getStatus() != UserStatus.PENDING) {
                throw new RequestAlreadyProcessedException(requestId);
            }
            
            // Get USER role
            Role userRole = roleRepository.findByName(UserRole.USER)
                    .orElseThrow(() -> new RoleNotFoundException("USER"));
            
            // Create the user
            Set<Role> roles = Set.of(userRole);
            
            User user = User.builder()
                    .username(request.getUsername())
                    .email(request.getEmail())
                    .firstName(request.getFirstName())
                    .lastName(request.getLastName())
                    .password(request.getPassword()) // Already encoded
                    .status(UserStatus.APPROVED)
                    .roles(roles)
                    .build();
            
            userRepository.save(user);
            
            // Update the request
            request.setStatus(UserStatus.APPROVED);
            request.setProcessedAt(LocalDateTime.now());
            request.setProcessedBy(adminId);
            request.setComments(comments);
            
            UserRegistrationRequest savedRequest = registrationRequestRepository.save(request);
            log.info("Registration request approved successfully. RequestId: {}", requestId);
            
            return savedRequest;
            
        } catch (RegistrationRequestNotFoundException | RequestAlreadyProcessedException | RoleNotFoundException e) {
            throw e; // Re-throw custom exceptions
        } catch (DataIntegrityViolationException e) {
            log.error("Data integrity violation during request approval", e);
            throw new DatabaseOperationException("approve registration request", e);
        } catch (Exception e) {
            log.error("Error approving registration request. RequestId: {}", requestId, e);
            throw new BaseException(ErrorCode.REQUEST_PROCESSING_FAILED, "Failed to approve registration request");
        }
    }
    
    @Transactional
    public UserRegistrationRequest rejectRequest(Long requestId, Long adminId, String comments) {
        try {
            log.info("Rejecting registration request. RequestId: {}, AdminId: {}", requestId, adminId);
            
            UserRegistrationRequest request = registrationRequestRepository.findById(requestId)
                    .orElseThrow(() -> new RegistrationRequestNotFoundException(requestId));
            
            if (request.getStatus() != UserStatus.PENDING) {
                throw new RequestAlreadyProcessedException(requestId);
            }
            
            request.setStatus(UserStatus.REJECTED);
            request.setProcessedAt(LocalDateTime.now());
            request.setProcessedBy(adminId);
            request.setComments(comments);
            
            UserRegistrationRequest savedRequest = registrationRequestRepository.save(request);
            log.info("Registration request rejected successfully. RequestId: {}", requestId);
            
            return savedRequest;
            
        } catch (RegistrationRequestNotFoundException | RequestAlreadyProcessedException e) {
            throw e; // Re-throw custom exceptions
        } catch (Exception e) {
            log.error("Error rejecting registration request. RequestId: {}", requestId, e);
            throw new BaseException(ErrorCode.REQUEST_PROCESSING_FAILED, "Failed to reject registration request");
        }
    }
}
```

---

## 6. Updated Security Configuration

```java
package com.example.prescreening.config;

import com.example.prescreening.security.CustomAccessDeniedHandler;
import com.example.prescreening.security.CustomAuthenticationEntryPoint;
import com.example.prescreening.security.JwtAuthenticationFilter;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true)
@RequiredArgsConstructor
public class SecurityConfig {
    
    private final UserDetailsService userDetailsService;
    private final JwtAuthenticationFilter jwtAuthenticationFilter;
    private final CustomAuthenticationEntryPoint authenticationEntryPoint;
    private final CustomAccessDeniedHandler accessDeniedHandler;
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
                .csrf(csrf -> csrf.disable())
                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/auth/**").permitAll()
                        .requestMatchers("/api/admin/**").hasRole("ADMIN")
                        .requestMatchers("/api/moderator/**").hasAnyRole("ADMIN", "MODERATOR")
                        .requestMatchers("/api/user/**").hasAnyRole("USER", "MODERATOR", "ADMIN")
                        .anyRequest().authenticated()
                )
                .exceptionHandling(ex -> ex
                        .authenticationEntryPoint(authenticationEntryPoint)
                        .accessDeniedHandler(accessDeniedHandler)
                )
                .authenticationProvider(authenticationProvider())
                .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
                .build();
    }
    
    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider authProvider = new DaoAuthenticationProvider();
        authProvider.setUserDetailsService(userDetailsService);
        authProvider.setPasswordEncoder(passwordEncoder());
        return authProvider;
    }
    
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

---

## 7. Updated Application Properties

```properties
# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/prescreening_db
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
spring.jpa.properties.hibernate.enable_lazy_load_no_trans=false
spring.jpa.open-in-view=false

# JWT Configuration
jwt.secret=mySecretKeyForJWTWhichShouldBeVeryLongAndSecure
jwt.expiration=86400000

# Server Configuration
server.port=8080

# Logging Configuration
logging.level.com.example.prescreening=DEBUG
logging.level.org.springframework.security=DEBUG
logging.level.org.hibernate.SQL=ERROR
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=ERROR

# Error handling
server.error.include-message=always
server.error.include-binding-errors=always
server.error.include-stacktrace=on_param
server.error.include-exception=false
```

## Summary

This comprehensive exception handling system provides:

1. **Global Exception Handling** - Centralized error management with `@RestControllerAdvice`
2. **Custom Exception Classes** - Specific exceptions for different error scenarios
3. **Security Exception Handling** - Proper handling of Spring Security exceptions
4. **Database Exception Handling** - Specific handling for database-related errors
5. **Validation Exception Handling** - Comprehensive validation error responses
6. **JWT Exception Handling** - Proper JWT token error management
7. **Structured Error Responses** - Consistent API error format
8. **Comprehensive Logging** - Detailed error logging with trace IDs
9. **Transaction Safety** - Proper transaction boundaries in service methods
10. **Production Ready** - Best practices for production environments

The system ensures that all exceptions are properly caught, logged, and returned as meaningful error responses to clients while maintaining security and not exposing sensitive information.
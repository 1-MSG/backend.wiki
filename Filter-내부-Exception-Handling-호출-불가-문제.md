### 1. 문제 정의

- Security 내부 Filter에서 JWT 토큰 만료 확인 후, Exception thow 시, ExceptionHander로 핸들링 안됨 문제.

### 2. 사실 수집

- Filter 에서 Exception 정상 발생 확인
- ExceptionHandler에서 감지 안됨

### 3. 원인추론

- ExceptionHandler 사용 미흡
- Filter → ExceptionHandler 사용 불가

### 4. 원인

- Filter는 Dispatcher Servlet 보다 앞단에 있고, 뒷단에 존재하는 ExceptionHander는 감지를 못하는게 정상
![Filter트러블슈팅 이미지](https://velog.velcdn.com/images%2Fhellonayeon%2Fpost%2F4ec2d270-11bd-43c7-ac02-829b0ae9b280%2Fimage.png)

### 5. 결과

<aside>
🚨 필터 내부에서 유효성 검증 실패 시, 바로 ApiResponse 하도록 코드 변경

</aside>

```jsx
protected void doFilterInternal(
        @NotNull HttpServletRequest request,
        @NotNull HttpServletResponse response,
        @NotNull FilterChain filterChain
    ) throws ServletException, IOException {
        final String authHeader = request.getHeader("Authorization");
        final String jwt;
        final String userUuid;

        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        jwt = authHeader.substring(7);
        
        **try {
            jwtTokenProvider.isTokenExpired(jwt);
            userUuid = jwtTokenProvider.validateAndGetUserUuid(jwt);
        } catch (ExpiredJwtException e) {
            log.error("Jwt Token is Expired = {}", e.toString());
            response.setStatus(HttpServletResponse.SC_BAD_REQUEST);
            response.setContentType("application/json");
            response.setCharacterEncoding("UTF-8");

            ObjectMapper mapper = new ObjectMapper();
            ObjectNode jsonResponse = mapper.createObjectNode();
            jsonResponse.put("status", ErrorStatus.TOKEN_EXPIRED.getStatus());
            jsonResponse.put("message", ErrorStatus.TOKEN_EXPIRED.getMessage());

            PrintWriter out = response.getWriter();
            out.print(jsonResponse.toString());
            return;
        }**

        if (SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = this.userDetailsService.loadUserByUsername(userUuid);
            UsernamePasswordAuthenticationToken authenticationToken = new UsernamePasswordAuthenticationToken(
                userDetails,
                null,
                userDetails.getAuthorities()
            );
            authenticationToken.setDetails(
                new WebAuthenticationDetailsSource().buildDetails(request));
            SecurityContextHolder.getContext().setAuthentication(authenticationToken);
        }

        filterChain.doFilter(request, response);
    }
```
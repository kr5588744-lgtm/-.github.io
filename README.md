<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PST.网络传媒 - 用创意驱动传播新可能</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Arial', sans-serif; }
        body { background-color: #121212; color: #fff; line-height: 1.6; }
        /* 导航栏样式 */
        .navbar { width: 100%; padding: 1.5rem 5%; display: flex; justify-content: space-between; align-items: center; background: rgba(18,18,18,0.9); backdrop-filter: blur(8px); position: fixed; top: 0; z-index: 999; }
        .logo { font-size: 1.8rem; font-weight: bold; color: #fff; text-decoration: none; }
        .nav-menu { display: flex; gap: 2.5rem; }
        .nav-menu a { color: #ccc; text-decoration: none; font-size: 1rem; transition: color 0.3s; }
        .nav-menu a:hover { color: #fff; }
        /* 英雄区样式 */
        .hero { height: 100vh; padding: 0 5%; display: flex; flex-direction: column; justify-content: center; background: linear-gradient(135deg, #1a1a1a 0%, #0f0f0f 100%); position: relative; margin-top: 80px; }
        .hero::before { content: ""; position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: url(https://picsum.photos/id/1/1920/1080) no-repeat center; background-size: cover; opacity: 0.1; mix-blend-mode: lighten; }
        .hero-content { position: relative; max-width: 800px; }
        .hero-title { font-size: 3.5rem; font-weight: bold; margin-bottom: 1rem; border-bottom: 1px solid #fff; padding-bottom: 0.5rem; }
        .hero-subtitle { font-size: 1.2rem; color: #bbb; margin-bottom: 2rem; }
        .btn-group { display: flex; gap: 1.5rem; }
        .btn { padding: 0.8rem 2rem; border-radius: 4px; text-decoration: none; font-weight: 500; transition: all 0.3s; }
        .btn-primary { background: #fff; color: #121212; }
        .btn-primary:hover { background: #eee; transform: translateY(-2px); }
        .btn-secondary { border: 1px solid #fff; color: #fff; background: transparent; }
        .btn-secondary:hover { background: rgba(255,255,255,0.1); transform: translateY(-2px); }
        /* 通用板块标题 */
        .section-title { font-size: 2rem; font-weight: bold; margin-bottom: 2rem; padding-left: 1rem; border-left: 3px solid #fff; }
        /* 服务板块 */
        .services { padding: 8rem 5%; background: #1a1a1a; }
        .services-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 2rem; }
        .service-card { background: #222; padding: 2rem; border-radius: 8px; transition: all 0.3s; }
        .service-card:hover { transform: translateY(-5px); box-shadow: 0 10px 20px rgba(0,0,0,0.3); }
        .service-icon { font-size: 2rem; margin-bottom: 1rem; color: #fff; }
        .service-title { font-size: 1.3rem; margin-bottom: 0.8rem; }
        .service-desc { color: #bbb; }
        /* 案例板块 */
        .cases { padding: 8rem 5%; background: #121212; }
        .cases-filter { display: flex; gap: 1.5rem; margin-bottom: 2rem; }
        .filter-btn { padding: 0.5rem 1.2rem; background: #222; border: none; color: #fff; border-radius: 4px; cursor: pointer; transition: background 0.3s; }
        .filter-btn:hover, .filter-btn.active { background: #fff; color: #121212; }
        .cases-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; }
        .case-card { background: #222; border-radius: 8px; overflow: hidden; transition: all 0.3s; }
        .case-card:hover { transform: translateY(-5px); box-shadow: 0 10px 20px rgba(0,0,0,0.3); }
        .case-img { width: 100%; height: 200px; object-fit: cover; }
        .case-info { padding: 1.5rem; }
        .case-title { font-size: 1.2rem; margin-bottom: 0.5rem; }
        .case-desc { color: #bbb; font-size: 0.9rem; }
        /* 团队板块 */
        .team { padding: 8rem 5%; background: #1a1a1a; }
        .team-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 2rem; }
        .team-card { background: #222; border-radius: 8px; overflow: hidden; transition: all 0.3s; }
        .team-card:hover { transform: translateY(-5px); box-shadow: 0 10px 20px rgba(0,0,0,0.3); }
        .team-img { width: 100%; height: 300px; object-fit: cover; }
        .team-info { padding: 1.5rem; text-align: center; }
        .team-name { font-size: 1.2rem; margin-bottom: 0.3rem; }
        .team-role { color: #bbb; font-size: 0.9rem; }
        /* 联系栏 */
        .contact { padding: 5rem 5%; background: #121212; border-top: 1px solid #222; }
        .contact-container { display: flex; justify-content: space-between; align-items: center; }
        .contact-text { font-size: 1.2rem; }
        .copyright { text-align: center; padding: 2rem 0; background: #0f0f0f; color: #bbb; font-size: 0.9rem; }
    </style>
    <!-- 引入图标库 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <!-- 导航栏 -->
    <nav class

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Neuroinclusion at Work</title>
  <style>
    :root {
      --purple: #5f4b8b;
      --blue: #0077b6;
      --teal: #0ab68b;
      --orange: #f29e4c;
      --yellow: #f9c74f;
      --light-bg: #f8f9fa;
      --white: #ffffff;
      --dark-text: #333333;
      --medium-text: #555555;
    }
    
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      color: var(--dark-text);
      line-height: 1.6;
      margin: 0;
      padding: 0;
      background-color: var(--light-bg);
    }
    
    .container {
      max-width: 1000px;
      margin: 0 auto;
      padding: 20px;
      background-color: var(--white);
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      border-radius: 12px;
    }
    
    h1, h2, h3 {
      margin-top: 0;
      color: var(--purple);
    }
    
    h1 {
      font-size: 36px;
      text-align: center;
      margin-bottom: 20px;
      border-bottom: 3px solid var(--teal);
      padding-bottom: 15px;
    }
    
    .subtitle {
      text-align: center;
      font-size: 20px;
      color: var(--medium-text);
      margin-bottom: 40px;
    }
    
    h2 {
      font-size: 24px;
      padding: 10px 0;
      margin-bottom: 20px;
      border-left: 5px solid var(--teal);
      padding-left: 15px;
    }
    
    h3 {
      font-size: 20px;
      color: var(--blue);
    }
    
    .section {
      margin-bottom: 40px;
      padding: 20px;
      border-radius: 8px;
      background-color: var(--white);
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
    }
    
    .intro {
      background-color: #f0f7ff;
      padding: 25px;
      border-radius: 12px;
      text-align: center;
    }
    
    .highlight-box {
      padding: 15px;
      border-radius: 8px;
      margin: 20px 0;
      background-color: #f3f4f6;
      border-left: 4px solid var(--blue);
    }
    
    .highlight-box.negative {
      border-left-color: #e63946;
    }
    
    .highlight-box.positive {
      border-left-color: var(--teal);
    }
    
    .definition {
      background-color: #f0f8ff;
      padding: 15px;
      border-radius: 8px;
      margin: 15px 0;
      border-left: 4px solid var(--purple);
    }
    
    .key-stats {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      margin: 20px 0;
    }
    
    .stat-box {
      width: 30%;
      margin-bottom: 20px;
      padding: 20px;
      text-align: center;
      border-radius: 8px;
      background-color: white;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      transition: transform 0.2s;
    }
    
    .stat-box:hover {
      transform: translateY(-5px);
    }
    
    .stat-value {
      font-size: 36px;
      font-weight: bold;
      color: var(--purple);
      margin-bottom: 8px;
    }
    
    .stat-label {
      font-size: 16px;
      color: var(--medium-text);
    }
    
    .principles {
      margin-top: 30px;
    }
    
    .principle {
      padding: 15px;
      margin-bottom: 15px;
      border-radius: 8px;
      background-color: #f8f9fc;
      border-left: 5px solid var(--orange);
      transition: all 0.2s;
    }
    
    .principle:hover {
      background-color: #f0f4f8;
    }
    
    .principle h3 {
      margin-top: 0;
      color: var(--dark-text);
    }
    
    .principle p {
      margin-bottom: 0;
    }
    
    .impact-container {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      margin: 20px 0;
    }
    
    .impact-item {
      width: 48%;
      margin-bottom: 15px;
      padding: 15px;
      border-radius: 8px;
      background-color: #f5f7fa;
      box-shadow: 0 1px 3px rgba(0,0,0,0.1);
      display: flex;
      align-items: center;
    }
    
    .impact-percentage {
      font-size: 24px;
      font-weight: bold;
      color: var(--teal);
      margin-right: 15px;
      min-width: 50px;
    }
    
    .impact-text {
      font-size: 15px;
    }
    
    .two-column {
      display: flex;
      justify-content: space-between;
      margin: 30px 0;
    }
    
    .column {
      width: 48%;
    }
    
    footer {
      margin-top: 50px;
      text-align: center;
      font-size: 14px;
      color: var(--medium-text);
      padding-top: 20px;
      border-top: 1px solid #e5e7eb;
    }
    
    .bar-chart-container {
      margin: 30px 0;
    }
    
    .bar-chart {
      width: 100%;
      background-color: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.05);
    }
    
    .bar-item {
      margin-bottom: 15px;
    }
    
    .bar-label {
      display: flex;
      justify-content: space-between;
      margin-bottom: 5px;
    }
    
    .bar-text {
      font-weight: 500;
    }
    
    .bar-percentage {
      font-weight: 600;
    }
    
    .bar-outer {
      height: 12px;
      background-color: #e5e7eb;
      border-radius: 6px;
      overflow: hidden;
    }
    
    .bar-inner {
      height: 100%;
      background-color: var(--teal);
      border-radius: 6px;
    }
    
    .icon {
      margin-right: 10px;
      color: var(--purple);
    }
    
    .center-box {
      text-align: center;
      margin: 30px auto;
      max-width: 600px;
      padding: 25px;
      background-color: #f5f7fa;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    
    @media (max-width: 768px) {
      .stat-box {
        width: 100%;
      }
      
      .impact-item {
        width: 100%;
      }
      
      .two-column {
        flex-direction: column;
      }
      
      .column {
        width: 100%;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <section class="intro">
      <h1>Neuroinclusion at Work</h1>
      <div class="subtitle">Key findings from the CIPD & Uptimize 2024 Report</div>
      
      <div class="definition">
        <h3><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="icon"><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="8" x2="12" y2="12"></line><line x1="12" y1="16" x2="12.01" y2="16"></line></svg>What is Neurodiversity?</h3>
        <p>Neurodiversity refers to the natural variation in human brain functioning - the infinite range of differences in individual human brain function and behavioral traits.</p>
        <p>A <strong>neuroinclusive workplace</strong> consciously and actively includes all types of information processing, learning and communication styles.</p>
      </div>
    </section>
    
    <section class="section">
      <h2>The Current State of Neuroinclusion</h2>
      
      <div class="key-stats">
        <div class="stat-box">
          <div class="stat-value">60%</div>
          <div class="stat-label">of employers say neuroinclusion is a focus for their organization</div>
        </div>
        
        <div class="stat-box">
          <div class="stat-value">53%</div>
          <div class="stat-label">of employees say their organization has an open and supportive climate where employees can talk about neurodiversity</div>
        </div>
        
        <div class="stat-box">
          <div class="stat-value">20%</div>
          <div class="stat-label">of neurodivergent employees have experienced harassment or discrimination at work</div>
        </div>
      </div>
      
      <div class="bar-chart-container">
        <h3>Organizational Focus on Neurodiversity</h3>
        <div class="bar-chart">
          <div class="bar-item">
            <div class="bar-label">
              <span class="bar-text">In EDI strategy/action plan</span>
              <span class="bar-percentage">33%</span>
            </div>
            <div class="bar-outer">
              <div class="bar-inner" style="width: 33%"></div>
            </div>
          </div>
          
          <div class="bar-item">
            <div class="bar-label">
              <span class="bar-text">Part of EDI work but not in strategy</span>
              <span class="bar-percentage">19%</span>
            </div>
            <div class="bar-outer">
              <div class="bar-inner" style="width: 19%"></div>
            </div>
          </div>
          
          <div class="bar-item">
            <div class="bar-label">
              <span class="bar-text">Focus but not within EDI</span>
              <span class="bar-percentage">8%</span>
            </div>
            <div class="bar-outer">
              <div class="bar-inner" style="width: 8%"></div>
            </div>
          </div>
          
          <div class="bar-item">
            <div class="bar-label">
              <span class="bar-text">Not a focus but planned</span>
              <span class="bar-percentage">6%</span>
            </div>
            <div class="bar-outer">
              <div class="bar-inner" style="width: 6%"></div>
            </div>
          </div>
          
          <div class="bar-item">
            <div class="bar-label">
              <span class="bar-text">Not a focus with no plans</span>
              <span class="bar-percentage">26%</span>
            </div>
            <div class="bar-outer">
              <div class="bar-inner" style="width: 26%; background-color: #e63946"></div>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <section class="section">
      <h2>Employee Experience & Impact</h2>
      
      <div class="two-column">
        <div class="column">
          <h3>Neurodivergent Employee Experiences</h3>
          <div class="highlight-box negative">
            <p><strong>33%</strong> report their experience at work has had a negative impact on their mental wellbeing</p>
            <p><strong>21%</strong> say it has negatively impacted their ability to perform well in their job</p>
            <p><strong>45%</strong> feel exhausted at work always or often (vs. 30% of neurotypical employees)</p>
          </div>
          
          <div class="highlight-box">
            <h4>Why neurodivergent employees don't disclose:</h4>
            <ul>
              <li>44% - It's a private matter they don't want to share</li>
              <li>37% - Concerned about assumptions based on stereotypes</li>
              <li>34% - Feel there's too much stigma</li>
              <li>29% - Concerned about possible impact on career</li>
            </ul>
          </div>
        </div>
        
        <div class="column">
          <h3>Support & Management</h3>
          <div class="bar-chart">
            <div class="bar-item">
              <div class="bar-label">
                <span class="bar-text">Feel supported by their employer</span>
                <span class="bar-percentage">49%</span>
              </div>
              <div class="bar-outer">
                <div class="bar-inner" style="width: 49%"></div>
              </div>
            </div>
            
            <div class="bar-item">
              <div class="bar-label">
                <span class="bar-text">Feel supported by their line manager</span>
                <span class="bar-percentage">57%</span>
              </div>
              <div class="bar-outer">
                <div class="bar-inner" style="width: 57%"></div>
              </div>
            </div>
            
            <div class="bar-item">
              <div class="bar-label">
                <span class="bar-text">Feel supported by colleagues</span>
                <span class="bar-percentage">57%</span>
              </div>
              <div class="bar-outer">
                <div class="bar-inner" style="width: 57%"></div>
              </div>
            </div>
            
            <div class="bar-item">
              <div class="bar-label">
                <span class="bar-text">Feel their manager welcomes different thinking styles</span>
                <span class="bar-percentage">54%</span>
              </div>
              <div class="bar-outer">
                <div class="bar-inner" style="width: 54%"></div>
              </div>
            </div>
            
            <div class="bar-item">
              <div class="bar-label">
                <span class="bar-text">Feel their manager designs work based on strengths</span>
                <span class="bar-percentage">46%</span>
              </div>
              <div class="bar-outer">
                <div class="bar-inner" style="width: 46%"></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <section class="section">
      <h2>Business Impact of Neuroinclusion</h2>
      
      <div class="highlight-box positive">
        <p>Of employers who have taken action to create a neuroinclusive organization:</p>
      </div>
      
      <div class="impact-container">
        <div class="impact-item">
          <div class="impact-percentage">63%</div>
          <div class="impact-text">Report positive impact on employee wellbeing</div>
        </div>
        
        <div class="impact-item">
          <div class="impact-percentage">60%</div>
          <div class="impact-text">Report positive impact on comfort in talking about neurodiversity</div>
        </div>
        
        <div class="impact-item">
          <div class="impact-percentage">59%</div>
          <div class="impact-text">Report positive impact on appreciation of different thinking styles</div>
        </div>
        
        <div class="impact-item">
          <div class="impact-percentage">55%</div>
          <div class="impact-text">Report positive impact on organizational culture</div>
        </div>
        
        <div class="impact-item">
          <div class="impact-percentage">53%</div>
          <div class="impact-text">Report positive impact on quality of people management</div>
        </div>
        
        <div class="impact-item">
          <div class="impact-percentage">52%</div>
          <div class="impact-text">Report positive impact on employee engagement</div>
        </div>
      </div>
      
      <div class="highlight-box">
        <h3>Most Effective Neuroinclusion Practices:</h3>
        <ol>
          <li>Flexible working (flexibility in hours and work location)</li>
          <li>Clear access to reasonable adjustments</li>
          <li>Education and awareness-raising about neurodiversity</li>
        </ol>
      </div>
    </section>
    
    <section class="section">
      <h2>Seven Guiding Principles for Creating a Neuroinclusive Workplace</h2>
      
      <div class="principles">
        <div class="principle">
          <h3>1. Understand your starting point and commit to action</h3>
          <p>Recognize that your organization is inherently neurodiverse. Create and commit to a long-term plan of action. HR upskilling in neuroinclusion delivers positive outcomes.</p>
        </div>
        
        <div class="principle">
          <h3>2. Create an open and supportive culture</h3>
          <p>Focus on creating psychological safety where people feel comfortable talking about neurodiversity. Start conversations based on an understanding of what neurodiversity means.</p>
        </div>
        
        <div class="principle">
          <h3>3. Consider neurodiversity in all people management</h3>
          <p>Don't wait for disclosure. Review all policies and processes to make them neuroinclusive, from hiring to progression. Train managers on neuroinclusion.</p>
        </div>
        
        <div class="principle">
          <h3>4. Let individuals lead their own journey</h3>
          <p>Be guided by each person's needs and preferences. Don't make assumptions. Invite adjustment requests from everyone to normalize the conversation.</p>
        </div>
        
        <div class="principle">
          <h3>5. Embrace flexible working</h3>
          <p>Enable flexibility in how, when and where people work. Focus on outcomes rather than process. Even small changes can make a significant difference.</p>
        </div>
        
        <div class="principle">
          <h3>6. Prioritize wellbeing continuously</h3>
          <p>Give managers time to focus on people management. Check in regularly. Take swift action to address wellbeing issues.</p>
        </div>
        
        <div class="principle">
          <h3>7. Amplify neurodivergent voices</h3>
          <p>Include neurodivergent staff in shaping neuroinclusion efforts. Recognize their contribution but don't over-burden them with educating the organization.</p>
        </div>
      </div>
      
      <div class="center-box">
        <h3>The Business Case for Neuroinclusion:</h3>
        <p>Organizations that embrace neuroinclusion can achieve benefits in talent acquisition, performance, wellbeing, retention, and innovation. Supporting all types of thinkers isn't just the right thing to do—it's good for business.</p>
      </div>
    </section>
    
    <footer>
      <p>Based on the "Neuroinclusion at Work Report 2024" by CIPD and Uptimize</p>
      <p>For the full report and guidance: <a href="https://www.cipd.org">cipd.org</a></p>
    </footer>
  </div>
</body>
</html>
% -------------------------------------------------------------------
% Overleaf-ready LaTeX document for "What I Learned" (HTML notes + Project)
% Author: Sweedal Pinto
% Instructions:
% 1) Upload your Delta Technology logo as: delta_logo.png
% 2) Upload your software image as: software.png
% 3) If you use different names, change the filenames in \includegraphics commands.
% -------------------------------------------------------------------
\documentclass[12pt,a4paper]{article}
\usepackage[margin=1in]{geometry}
\usepackage{graphicx}
\usepackage{setspace}
\usepackage{parskip}
\usepackage{hyperref}
\usepackage{fancyhdr}
\usepackage{xcolor}
\usepackage{listings}
\usepackage{titling}
\usepackage{tcolorbox}

% ---------- Page style ----------
\pagestyle{fancy}
\fancyhf{}
\lhead{HTML Learning Journey — Practical Insights}
\rhead{Sweedal Pinto}
\cfoot{\thepage}

% ---------- Listings (HTML) ----------
\lstdefinelanguage{HTML5}{
  language=HTML,
  morecomment=[s]{<!--}{-->},
  morestring=[b]",
}
\lstset{
  language=HTML5,
  basicstyle=\ttfamily\small,
  breaklines=true,
  showstringspaces=false,
  frame=single,
  numbers=left,
  numberstyle=\tiny,
  captionpos=b
}

% ---------- Title Page ----------
\begin{document}

\begin{titlepage}
    \centering
    \vspace*{1cm}

    % ---------- Logo ----------
    \includegraphics[width=0.35\textwidth]{delta_logo.png}\\[1.5cm]

    % ---------- Main Title ----------
    {\Huge \textbf{\textcolor{blue!80!black}{My HTML Journey}}}\\[6pt]
    {\LARGE \textit{A Practical Guide to HTML (HyperText Markup Language)}}\\[1.2cm]

    % ---------- Decorative Lines ----------
    \textcolor{blue!70!black}{\rule{\textwidth}{2pt}}\\[0.2cm]
 

    % ---------- Subtitle Box ----------
    \begin{tcolorbox}[colback=blue!10!white,colframe=blue!70!black, width=0.85\textwidth, boxrule=1pt, arc=4mm, auto center]
        \centering
        \large This document presents a concise summary of core HTML concepts and a simple portfolio project implemented using only HTML. It serves as a foundation for building, practicing, and enhancing web development skills.
    \end{tcolorbox}

    \vspace{1.5cm}

    % ---------- Author ----------
    {\Large \textbf{Sweedal Pinto}}\\[4pt]
    {\large Software Developer | Learner }\\[2pt]
    {\large Delta Technology}\\[1.5cm]

  

   

    \vfill
\end{titlepage}

\clearpage



% ---------------- Table of contents ----------------
\tableofcontents
\thispagestyle{empty}
\clearpage

% ---------------- Introduction ----------------
\section*{Introduction}
\addcontentsline{toc}{section}{Introduction}
\onehalfspacing
HTML (HyperText Markup Language) is the foundational language of the World Wide Web and plays a crucial role in the creation, structure, and presentation of content on web pages. It serves as the backbone of all websites, enabling developers to organize text, embed media, link pages, and define the layout of a webpage. HTML is easy to learn yet powerful enough to support modern web development practices when paired with CSS, JavaScript, and various frameworks.

This document provides a comprehensive overview of the HTML concepts learned up to this point. It explains every topic in a step-by-step way — from basic structure and elements to tables, forms, multimedia components, semantic elements, and modern HTML5 features. Each concept is supported with examples to help build a strong foundation for practical web development.

Along with the theoretical understanding, this document also includes a simple hands-on project: a portfolio website created entirely using HTML. This project demonstrates how the discussed concepts can be applied in real-world development, helping learners connect theory with practice.

The objective of this document is to serve as a structured reference for understanding HTML, making it suitable for personal learning, academic submission, internships, and company-based documentation. Images, sample code snippets, and project output screenshots are included to ensure that the entire document compiles smoothly in Overleaf and provides clear visual support for the reader.

\clearpage

% ---------------- Contents: HTML Notes ----------------
\section*{1. HTML Learning Journey}
\addcontentsline{toc}{section}{1. HTML Learning Journey}


\subsection{1. What is HTML?}
HTML is the standard language used to create webpages. It uses tags to instruct the browser on how to display content (text, images, links, forms, etc.).

\subsubsection*{Example}
\begin{lstlisting}[caption={Basic HTML skeleton}, numbers=none]
<!DOCTYPE html>
<html>
<head>
  <title>My First HTML Page</title>
</head>
<body>
  <h1>Welcome to HTML!</h1>
  <p>This is my first webpage.</p>
</body>
</html>
\end{lstlisting}


\subsection{2. Basic Structure of an HTML Document}
\begin{longtable}{@{}p{0.28\textwidth} p{0.62\textwidth}@{}}
\toprule
Tag & Description \\ \midrule
\texttt{<!DOCTYPE html>} & Declares the document as HTML5 \\
\texttt{<html>} & Root element of the HTML document \\
\texttt{<head>} & Contains metadata, title, links, and styles \\
\texttt{<title>} & Sets the title in the browser tab \\
\texttt{<body>} & Contains visible content of the webpage \\
\bottomrule
\end{longtable}

\subsection{3. HTML Elements and Tags}

HTML is made up of \textbf{elements}, and each element is represented using \textbf{tags}.  
An element usually consists of:

\begin{itemize}
    \item \textbf{Opening tag}
    \item \textbf{Content}
    \item \textbf{Closing tag}
\end{itemize}

\noindent
For example:
\begin{lstlisting}[numbers=none]
<p>This is a paragraph.</p>
\end{lstlisting}

\subsubsection*{3.1 Types of HTML Elements}
HTML elements can be classified in different ways based on how they behave.

\paragraph{(a) Container Elements}
These elements wrap content between an opening and a closing tag.
\begin{lstlisting}[numbers=none]
<h1>My Heading</h1>
<div>This is a container element.</div>
\end{lstlisting}

\paragraph{(b) Empty (Self-Closing) Elements}
These elements do not contain content and do not require a closing tag.
\begin{lstlisting}[numbers=none]
<br>
<hr>
<img src="image.jpg" alt="Description">
\end{lstlisting}

\subsubsection*{3.2 Nested Elements}
HTML elements can be placed inside one another. This is called \textbf{nesting}.
\begin{lstlisting}[numbers=none]
<p>This is a <strong>very important</strong> sentence.</p>
\end{lstlisting}

\subsubsection*{3.3 Block-Level vs Inline Elements}
Elements are also categorized by how they appear on the webpage.

\paragraph{Block-level Elements}
Always start on a new line and take full width.
\begin{lstlisting}[numbers=none]
<div>
  <h2>Block Level Element</h2>
</div>
\end{lstlisting}

\paragraph{Inline Elements}
They do not start on a new line and take only the space needed.
\begin{lstlisting}[numbers=none]
<p>This is <span>inline text</span> within a paragraph.</p>
\end{lstlisting}

\subsubsection*{3.4 Attributes in Elements}
Attributes provide additional information about an element.
\begin{lstlisting}[numbers=none]
<a href="https://example.com">Visit Example</a>

<img src="photo.jpg" alt="Profile Photo" width="200">
\end{lstlisting}

\subsubsection*{3.5 Real-Life Example of Multiple Tags Working Together}
\begin{lstlisting}[numbers=none]
<div>
  <h1>Welcome to My Website</h1>
  <p>Hello, I am Sweedal Pinto.</p>
  <img src="profile.jpg" alt="My Photo">
</div>
\end{lstlisting}


\subsection{4. Headings in HTML}
HTML provides six levels of headings, ranging from \texttt{<h1>} (highest level) to \texttt{<h6>} (lowest level). These headings help structure the content on a webpage and define hierarchy.

\subsubsection*{4.1 Purpose of Headings}
\begin{itemize}
    \item Helps users understand the document structure.
    \item Improves accessibility for screen readers.
    \item Plays an important role in SEO for identifying important content.
    \item Makes content readable and well-organized.
\end{itemize}

\subsubsection*{4.2 Example of All Heading Levels}
Below is an example showing all six heading levels from largest to smallest:

\begin{lstlisting}[numbers=none]
<h1>Main Heading (Largest)</h1>
<h2>Section Heading</h2>
<h3>Subsection Heading</h3>
<h4>Subtopic Heading</h4>
<h5>Smaller Division Heading</h5>
<h6>Minor Note Heading (Smallest)</h6>
\end{lstlisting}

\subsubsection*{4.3 Visual Difference}
\begin{itemize}
    \item \texttt{<h1>} is the biggest and most prominent.
    \item Each heading level (\texttt{h2} to \texttt{h6}) decreases in size.
    \item \texttt{<h6>} is the smallest and least emphasized.
\end{itemize}

\subsubsection*{4.4 Recommended Usage}
\begin{itemize}
    \item Use \texttt{<h1>} only once per page.
    \item Use \texttt{<h2>} for major sections.
    \item Use \texttt{<h3>} for subsections.
    \item Use \texttt{<h4>}, \texttt{<h5>}, and \texttt{<h6>} for deeper levels of detail.
\end{itemize}

\subsubsection*{4.5 Properly Structured Example with All Headings}
\begin{lstlisting}[numbers=none]
<h1>My Portfolio</h1>

<h2>About Me</h2>
<p>I am an aspiring web developer.</p>

<h3>Education</h3>
<h4>Undergraduate Degree</h4>
<p>Computer Science Engineering</p>

<h5>College Activities</h5>
<ul>
  <li>Technical Club Member</li>
  <li>Project Coordinator</li>
</ul>

<h6>Note</h6>
<p>This is the smallest heading.</p>
\end{lstlisting}


\subsection{5. Paragraph and Line Break}
\begin{lstlisting}
<p>This is a paragraph.</p>
<br>
<p>This is another paragraph.</p>
\end{lstlisting}

\subsection{6. Text Formatting Tags}

HTML provides several formatting tags to style or emphasize text. Some tags are purely visual (non-semantic), while others carry semantic meaning, which helps search engines and screen readers understand the importance of the text.

\subsubsection*{6.1 Common Formatting Tags}
\begin{itemize}[noitemsep]
    \item \texttt{<b>} — Makes text bold (visual only, no meaning).
    \item \texttt{<i>} — Displays italic text (visual emphasis).
    \item \texttt{<u>} — Underlines text.
    \item \texttt{<strong>} — Indicates strong importance (semantic bold).
    \item \texttt{<em>} — Emphasizes text (semantic italic).
    \item \texttt{<mark>} — Highlights text with a yellow background.
    \item \texttt{<small>} — Shows smaller-sized text.
    \item \texttt{<del>} — Displays deleted/removed text with a strike-through.
    \item \texttt{<ins>} — Displays inserted/added text (usually underlined).
    \item \texttt{<sub>} — Subscript text (e.g., H\textsubscript{2}O).
    \item \texttt{<sup>} — Superscript text (e.g., X\textsuperscript{2}).
\end{itemize}

\subsubsection*{6.2 Semantic vs Non-Semantic Formatting}
\begin{itemize}
    \item \textbf{Semantic tags} (\texttt{<strong>}, \texttt{<em>}) convey meaning.  
    They help with accessibility and SEO.
    \item \textbf{Non-semantic tags} (\texttt{<b>}, \texttt{<i>}, \texttt{<u>}) only change appearance.
\end{itemize}

\subsubsection*{6.3 Example Demonstration}
\begin{lstlisting}[numbers=none]
<p>This is <b>bold</b> text.</p>
<p>This is <i>italic</i> text.</p>
<p>This is <u>underlined</u> text.</p>

<p>This is <strong>important</strong> information.</p>
<p>This is <em>emphasized</em> text.</p>

<p>Use <mark>highlight</mark> for attention.</p>

<p>Regular price: <del>$100</del> <ins>$80</ins></p>

<p>Chemical formula: H<sub>2</sub>O</p>
<p>Math expression: x<sup>2</sup> + y<sup>2</sup></p>
\end{lstlisting}

\subsubsection*{6.4 Best Practices}
\begin{itemize}
    \item Use \texttt{<strong>} and \texttt{<em>} instead of \texttt{<b>} and \texttt{<i>} when meaning is important.
    \item Avoid overusing formatting tags—keep the page clean and readable.
    \item Combine CSS with HTML for advanced styling instead of only using formatting tags.
\end{itemize}


\subsection*{7. HTML Comments}

HTML comments are used to add notes inside the code that are not displayed on the webpage. They help in explaining the structure, disabling code temporarily, or leaving reminders for developers.

\begin{itemize}
    \item Comments are ignored by the browser.
    \item They are useful for documentation and debugging.
    \item Syntax: anything written between \texttt{<!--} and \texttt{-->} becomes a comment.
\end{itemize}

\textbf{Syntax:}
\begin{lstlisting}[numbers=none]
<!-- This is a comment -->
\end{lstlisting}

\textbf{Examples:}

\begin{lstlisting}[numbers=none]
<!-- Main heading of the page -->
<h1>Welcome to My Website</h1>

<!-- TODO: Add a footer here later -->
<p>This is a demo webpage.</p>

<!-- <img src="banner.png">  This image is temporarily disabled -->
\end{lstlisting}


\subsection{8. Lists}

HTML provides two main types of lists for organizing content: \textbf{ordered} and \textbf{unordered} lists.

\subsubsection*{Ordered List (\texttt{<ol>})}
An ordered list displays items in a specific sequence. The browser automatically numbers the list items (1, 2, 3...). Ordered lists are useful when the order matters, such as steps in a process or ranking items.

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<ol>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ol>
\end{lstlisting}

\subsubsection*{Unordered List (\texttt{<ul>})}
An unordered list displays bullet points instead of numbers. This is used when the order does not matter, such as listing ingredients or displaying features.

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<ul>
  <li>Apple</li>
  <li>Banana</li>
</ul>
\end{lstlisting}

\subsubsection*{List Item (\texttt{<li>} )}
Both ordered and unordered lists use the \texttt{<li>} tag for each item. Each \texttt{<li>} represents one element in the list.



\subsection{9. Links}

Links (also called \textbf{hyperlinks}) are one of the most important elements in HTML. They allow users to navigate from one page to another, open websites, download files, jump to sections on the same page, or trigger actions such as email or phone calls.

\subsubsection*{Basic Link Structure}
Links are created using the \texttt{<a>} (anchor) tag.  
The most important attribute is \texttt{href}, which defines the destination URL.

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<a href="https://www.google.com" target="_blank">Visit Google</a>
\end{lstlisting}

\begin{itemize}
    \item \texttt{href}: Specifies the URL or the destination.
    \item \texttt{target="_blank"}: Opens the link in a new tab.
    \item Link text: The clickable part seen by users.
\end{itemize}

\subsubsection*{Types of Links}

\textbf{1. External Links} — Take the user to another website.
\begin{lstlisting}[numbers=none]
<a href="https://www.wikipedia.org">Go to Wikipedia</a>
\end{lstlisting}

\textbf{2. Internal Links} — Navigate between pages inside the same website.
\begin{lstlisting}[numbers=none]
<a href="about.html">About Us</a>
\end{lstlisting}

\textbf{3. Link to a Section on the Same Page}  
Use an \texttt{id} attribute and a hash (\#).
\begin{lstlisting}[numbers=none]
<a href="#contact">Go to Contact Section</a>

<h2 id="contact">Contact Us</h2>
\end{lstlisting}

\textbf{4. Email Links} — Opens the user's mail app with a pre-filled email.
\begin{lstlisting}[numbers=none]
<a href="mailto:example@gmail.com">Send Email</a>
\end{lstlisting}

\textbf{5. Phone Call Link} — Used mainly on mobile devices.
\begin{lstlisting}[numbers=none]
<a href="tel:+911234567890">Call Now</a>
\end{lstlisting}

\subsubsection*{Target Attribute Options}
\begin{itemize}
    \item \texttt{\_self} — Opens in the same tab (default).
    \item \texttt{\_blank} — Opens in a new tab.
    \item \texttt{\_parent} — Opens in the parent frame.
    \item \texttt{\_top} — Opens in the full body of the window.
\end{itemize}

\subsubsection*{Link Styling}
Links can be styled using CSS: color, hover effects, underline removal, etc.

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<a href="#" style="color: blue; text-decoration: none;">
  Styled Link
</a>
\end{lstlisting}


\subsection{10. Images}

Images are inserted in HTML using the \texttt{<img>} tag. This tag is self-closing and does not require a closing tag. Images make webpages visually appealing and help convey information more effectively.

\subsubsection*{Basic Syntax}
\begin{lstlisting}[numbers=none]
<img src="image.jpg" alt="Description" width="300" height="200">
\end{lstlisting}

\begin{itemize}
    \item \texttt{src}: Specifies the path or URL of the image file.
    \item \texttt{alt}: Alternative text shown if the image fails to load; also improves accessibility for screen readers.
    \item \texttt{width}, \texttt{height}: Control the display size of the image.
\end{itemize}

\subsubsection*{Common Image Formats}
\begin{itemize}
    \item \textbf{JPG/JPEG} – Best for photographs.
    \item \textbf{PNG} – Supports transparency; good for logos and icons.
    \item \textbf{GIF} – Supports animation.
    \item \textbf{WEBP} – Modern format providing high quality with smaller file size.
    \item \textbf{SVG} – Scalable Vector Graphics; ideal for logos and illustrations.
\end{itemize}

\subsubsection*{Images from a URL}
Images can be loaded directly from an online source.
\begin{lstlisting}[numbers=none]
<img src="https://example.com/photo.png" alt="Online Image">
\end{lstlisting}

\subsubsection*{Responsive Images}
To make images adjust automatically on different screen sizes, use:
\begin{lstlisting}[numbers=none]
<img src="image.jpg" alt="Sample" style="width: 100%; height: auto;">
\end{lstlisting}

\subsubsection*{Adding a Border or Styling}
Images can be styled using CSS.
\begin{lstlisting}[numbers=none]
<img src="image.jpg" alt="Styled Image" 
     style="border: 2px solid black; border-radius: 10px;">
\end{lstlisting}

\subsubsection*{Image as a Link}
An image can also act as a clickable link.
\begin{lstlisting}[numbers=none]
<a href="https://www.google.com">
  <img src="google-logo.png" alt="Google">
</a>
\end{lstlisting}

\subsubsection*{Figure and Caption}
For semantic HTML, you can wrap an image with a caption using \texttt{<figure>} and \texttt{<figcaption>}.
\begin{lstlisting}[numbers=none]
<figure>
  <img src="sunset.jpg" alt="Sunset view" width="300">
  <figcaption>A beautiful sunset.</figcaption>
</figure>
\end{lstlisting}


\subsection{11. Tables}

Tables in HTML are used to display data in rows and columns. They are useful for showing structured information such as schedules, reports, pricing, and comparisons. A table is created using the \texttt{<table>} tag, and it is made up of rows and cells.

\subsubsection*{Basic Example}
\begin{lstlisting}[numbers=none]
<table border="1">
  <tr><th>Name</th><th>Age</th></tr>
  <tr><td>Sweedal</td><td>21</td></tr>
</table>
\end{lstlisting}

\begin{itemize}
    \item \texttt{<table>} — Container for the table.
    \item \texttt{<tr>} — Table row.
    \item \texttt{<th>} — Header cell (bold and centered by default).
    \item \texttt{<td>} — Regular data cell.
\end{itemize}

\subsubsection*{Table Structure}
An HTML table is built in a hierarchical way:
\begin{itemize}
    \item The table begins with \texttt{<table>}.
    \item Each row is created using \texttt{<tr>}.
    \item Inside each row, you place header cells \texttt{<th>} or data cells \texttt{<td>}.
\end{itemize}

\subsubsection*{Adding a Caption}
A caption gives a title to the table.
\begin{lstlisting}[numbers=none]
<table border="1">
  <caption>Student Details</caption>
  <tr><th>Name</th><th>Age</th></tr>
  <tr><td>Sweedal</td><td>21</td></tr>
</table>
\end{lstlisting}

\subsubsection*{Using Thead, Tbody, Tfoot}
These tags improve table organization and accessibility.
\begin{lstlisting}[numbers=none]
<table border="1">
  <thead>
    <tr><th>Name</th><th>Age</th></tr>
  </thead>
  <tbody>
    <tr><td>Sweedal</td><td>21</td></tr>
    <tr><td>Manoj</td><td>23</td></tr>
  </tbody>
  <tfoot>
    <tr><td colspan="2">End of Data</td></tr>
  </tfoot>
</table>
\end{lstlisting}

\subsubsection*{Rowspan and Colspan}
Use \texttt{rowspan} to merge cells vertically and \texttt{colspan} to merge cells horizontally.

\textbf{Colspan Example:}
\begin{lstlisting}[numbers=none]
<table border="1">
  <tr><th colspan="2">Student Info</th></tr>
  <tr><td>Name</td><td>Sweedal</td></tr>
</table>
\end{lstlisting}

\textbf{Rowspan Example:}
\begin{lstlisting}[numbers=none]
<table border="1">
  <tr>
    <td rowspan="2">Sweedal</td>
    <td>21</td>
  </tr>
  <tr><td>India</td></tr>
</table>
\end{lstlisting}

\subsubsection*{Styling a Table}
Tables can be styled using CSS for better appearance.

\textbf{Adding padding and colors:}
\begin{lstlisting}[numbers=none]
<table style="border-collapse: collapse;">
  <tr>
    <th style="padding: 10px; background-color: lightgray;">Name</th>
    <th style="padding: 10px;">Age</th>
  </tr>
  <tr>
    <td style="padding: 10px;">Sweedal</td>
    <td style="padding: 10px;">21</td>
  </tr>
</table>
\end{lstlisting}

\subsubsection*{Border Collapse}
\texttt{border-collapse} removes the spacing between table borders.

\begin{lstlisting}[numbers=none]
<table style="border-collapse: collapse;" border="1">
  <tr><th>Name</th><th>Age</th></tr>
  <tr><td>Sweedal</td><td>21</td></tr>
</table>
\end{lstlisting}

\subsubsection*{Striped Table (Alternate Row Colors)}
\begin{lstlisting}[numbers=none]
<table border="1" style="border-collapse: collapse;">
  <tr style="background-color: #f2f2f2;">
    <th>Name</th><th>Age</th>
  </tr>
  <tr><td>Sweedal</td><td>21</td></tr>
  <tr style="background-color: #f2f2f2;">
    <td>Rahul</td><td>20</td>
  </tr>
</table>
\end{lstlisting}

\subsubsection*{Responsive Table}
To make tables scrollable on small screens:
\begin{lstlisting}[numbers=none]
<div style="overflow-x: auto;">
  <table border="1">
    <tr><th>Name</th><th>Age</th><th>City</th></tr>
    <tr><td>Sweedal</td><td>21</td><td>Bangalore</td></tr>
  </table>
</div>
\end{lstlisting}


\subsection{12. Forms}

HTML forms are used to collect input from the user and send the data to a server for processing. A basic form contains the \texttt{<form>} element along with various input fields such as text boxes, buttons, radio buttons, checkboxes, and so on.

\subsubsection*{Basic Example}
\begin{lstlisting}[numbers=none]
<form action="/submit" method="post">
  <label>Name:</label>
  <input type="text" name="username">
  <input type="submit" value="Send">
</form>
\end{lstlisting}

\subsubsection*{Explanation}

\paragraph{1. The \texttt{<form>} Element}
The \texttt{<form>} tag defines the start of a form. Important attributes include:
\begin{itemize}
    \item \textbf{action}: The URL where the form data will be sent.
    \item \textbf{method}: Defines how the data is submitted.
    \begin{itemize}
        \item \texttt{GET} — data sent via URL
        \item \texttt{POST} — data sent securely in the request body
    \end{itemize}
\end{itemize}

\paragraph{2. The \texttt{<label>} Element}
Labels describe the purpose of form fields and improve accessibility.

\begin{lstlisting}[numbers=none]
<label for="username">Name:</label>
<input type="text" id="username" name="username">
\end{lstlisting}

\paragraph{3. The \texttt{<input>} Element}
The \texttt{<input>} element collects user data. Important attributes:
\begin{itemize}
    \item \textbf{type} — defines input type (text, email, password...)
    \item \textbf{name} — key used during submission
    \item \textbf{placeholder} — hint shown inside the field
    \item \textbf{required} — makes field mandatory
\end{itemize}

Example:
\begin{lstlisting}[numbers=none]
<input type="text" name="username" placeholder="Enter your name" required>
\end{lstlisting}

\paragraph{4. Submit Button}
This button sends the form data to the server.

\begin{lstlisting}[numbers=none]
<input type="submit" value="Send">
\end{lstlisting}

\subsubsection*{Common Input Types}

\textbf{Text Input}
\begin{lstlisting}[numbers=none]
<input type="text">
\end{lstlisting}

\textbf{Password Input}
\begin{lstlisting}[numbers=none]
<input type="password">
\end{lstlisting}

\textbf{Email Input}
\begin{lstlisting}[numbers=none]
<input type="email">
\end{lstlisting}

\textbf{Number Input}
\begin{lstlisting}[numbers=none]
<input type="number">
\end{lstlisting}

\textbf{Radio Buttons}
\begin{lstlisting}[numbers=none]
<input type="radio" name="gender" value="male"> Male
<input type="radio" name="gender" value="female"> Female
\end{lstlisting}

\textbf{Checkboxes}
\begin{lstlisting}[numbers=none]
<input type="checkbox" name="skills" value="html"> HTML
\end{lstlisting}

\textbf{Date Input}
\begin{lstlisting}[numbers=none]
<input type="date">
\end{lstlisting}

\subsubsection*{Textarea}
\begin{lstlisting}[numbers=none]
<textarea name="message" rows="4" cols="30"></textarea>
\end{lstlisting}

\subsubsection*{Dropdown Menu}
\begin{lstlisting}[numbers=none]
<select name="city">
  <option value="blr">Bengaluru</option>
  <option value="ooty">Ooty</option>
</select>
\end{lstlisting}

\subsubsection*{Complete Example Form}
\begin{lstlisting}[numbers=none]
<form action="/submit" method="post">

  <label for="username">Name:</label>
  <input type="text" id="username" name="username" required><br><br>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required><br><br>

  <label>Gender:</label>
  <input type="radio" name="gender" value="male"> Male
  <input type="radio" name="gender" value="female"> Female<br><br>

  <label>Message:</label>
  <textarea name="message" rows="4" cols="40"></textarea><br><br>

  <input type="submit" value="Send">
</form>
\end{lstlisting}

\subsubsection*{How Form Submission Works}
When the user submits a form:
\begin{itemize}
    \item the browser collects all input values,
    \item sends them to the server via GET or POST,
    \item server processes and responds (success, error, redirect).
\end{itemize}



\subsection{13. Input Types}

HTML provides different input types to collect various kinds of user data in forms. Each input type allows the user to enter specific kinds of information such as text, numbers, files, dates, and more. Below are the most commonly used input types along with explanations and examples.

\subsubsection*{1. Text Input}
Used to collect single-line plain text such as names or usernames.

\begin{lstlisting}[numbers=none]
<input type="text" name="fullname" placeholder="Enter your name">
\end{lstlisting}

\textbf{Features:}
\begin{itemize}
    \item Accepts letters, numbers, and symbols.
    \item Commonly used for names, addresses, and general text fields.
\end{itemize}

\subsubsection*{2. Password Input}
Used to hide user input, usually for login forms.

\begin{lstlisting}[numbers=none]
<input type="password" name="userpass" placeholder="Enter password">
\end{lstlisting}

\textbf{Features:}
\begin{itemize}
    \item Characters are masked (•••••).
    \item Helps protect sensitive information.
\end{itemize}

\subsubsection*{3. Email Input}
Used to collect valid email addresses.

\begin{lstlisting}[numbers=none]
<input type="email" name="email" placeholder="example@mail.com">
\end{lstlisting}

\textbf{Features:}
\begin{itemize}
    \item Validates email format automatically.
    \item Shows error if the email structure is incorrect.
\end{itemize}

\subsubsection*{4. Number Input}
Allows the user to enter numerical values only.

\begin{lstlisting}[numbers=none]
<input type="number" name="age" min="1" max="100">
\end{lstlisting}

\textbf{Features:}
\begin{itemize}
    \item Arrow buttons appear for increasing or decreasing values.
    \item Can restrict range using \texttt{min} and \texttt{max}.
\end{itemize}

\subsubsection*{5. Radio Button}
Allows the user to select only one option from a group.

\begin{lstlisting}[numbers=none]
<input type="radio" name="gender" value="male"> Male
<input type="radio" name="gender" value="female"> Female
\end{lstlisting}

\textbf{Features:}
\begin{itemize}
    \item All options with the same \texttt{name} behave as a group.
    \item Only one choice can be selected.
\end{itemize}

\subsubsection*{6. Checkbox}
Allows the user to select multiple options.

\begin{lstlisting}[numbers=none]
<input type="checkbox" name="skills" value="html"> HTML
<input type="checkbox" name="skills" value="css"> CSS
\end{lstlisting}

\textbf{Features:}
\begin{itemize}
    \item Multiple selections allowed.
    \item Commonly used for preferences, skills, or agreements.
\end{itemize}

\subsubsection*{7. File Upload}
Allows the user to upload files such as images, PDFs, documents, etc.

\begin{lstlisting}[numbers=none]
<input type="file" name="resume">
\end{lstlisting}

\textbf{Features:}
\begin{itemize}
    \item Opens a file picker window.
    \item Can limit file types using the \texttt{accept} attribute.
\end{itemize}

Example:
\begin{lstlisting}[numbers=none]
<input type="file" name="photo" accept="image/*">
\end{lstlisting}

\subsubsection*{8. Date Input}
Used to select a date from a calendar picker.

\begin{lstlisting}[numbers=none]
<input type="date" name="dob">
\end{lstlisting}

\textbf{Features:}
\begin{itemize}
    \item Displays a calendar pop-up.
    \item Ensures consistent date format.
\end{itemize}

\subsubsection*{Summary Table}

\begin{itemize}
    \item \textbf{text} — general text input
    \item \textbf{password} — masked text input
    \item \textbf{email} — email-specific input with validation
    \item \textbf{number} — numeric input with range controls
    \item \textbf{radio} — single-choice selection
    \item \textbf{checkbox} — multiple selection
    \item \textbf{file} — file upload field
    \item \textbf{date} — calendar date picker
\end{itemize}



\subsection{14. Div and Span}

HTML provides two commonly used container elements — \texttt{<div>} and \texttt{<span>}. These elements help group content and apply styles or layout structures using CSS. They do not have any default appearance but act as wrappers for organizing webpage content.

\subsubsection*{1. The \texttt{<div>} Element (Block-level Container)}

The \texttt{<div>} tag is used to group large sections of HTML. It is a \textbf{block-level} element, meaning:
\begin{itemize}
    \item It starts on a new line.
    \item It occupies the full width available.
    \item It is commonly used to build page layout sections such as headers, footers, sidebars, and content blocks.
\end{itemize}

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<div>
  <h2>About Me</h2>
  <p>I am Sweedal Pinto, a software developer.</p>
</div>
\end{lstlisting}

\textbf{With Styling:}
\begin{lstlisting}[numbers=none]
<div style="background-color: lightblue; padding: 10px;">
  This is a styled block section.
</div>
\end{lstlisting}

\subsubsection*{2. The \texttt{<span>} Element (Inline Container)}

The \texttt{<span>} tag is used to style or highlight small portions of text. It is an \textbf{inline} element, meaning:
\begin{itemize}
    \item It does not start on a new line.
    \item It takes up only the required width.
    \item It is ideal for styling words, short phrases, or inline parts of text.
\end{itemize}

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<p>This is a <span style="color:red;">highlight</span> word.</p>
\end{lstlisting}

\subsubsection*{3. Key Differences Between \texttt{<div>} and \texttt{<span>} }

\begin{itemize}
    \item \textbf{Display Type:}
    \begin{itemize}
        \item \texttt{<div>} is block-level.
        \item \texttt{<span>} is inline-level.
    \end{itemize}

    \item \textbf{Usage:}
    \begin{itemize}
        \item \texttt{<div>} is used for grouping large sections of content.
        \item \texttt{<span>} is used for styling small text portions.
    \end{itemize}

    \item \textbf{Layout:}
    \begin{itemize}
        \item \texttt{<div>} helps in page layout, grids, and structure.
        \item \texttt{<span>} helps in text formatting inside paragraphs.
    \end{itemize}
\end{itemize}

\subsubsection*{4. When to Use Each}

\textbf{Use \texttt{<div>}  when:}
\begin{itemize}
    \item creating sections like header, footer, sidebar.
    \item grouping multiple elements together.
    \item applying layout-related CSS (flexbox, grid).
\end{itemize}

\textbf{Use \texttt{<span>}  when:}
\begin{itemize}
    \item you need to style a part of a sentence.
    \item you apply color, font style, or highlight text.
\end{itemize}

\subsubsection*{5. Nested Example}

\begin{lstlisting}[numbers=none]
<div style="border: 1px solid black; padding: 10px;">
  <h3>Profile</h3>
  <p>Hello, I am <span style="font-weight: bold;">Sweedal Pinto</span>.</p>
</div>
\end{lstlisting}

This example shows how \texttt{<div>} provides structure and \texttt{<span>} adds inline formatting.



\subsection{15. HTML Attributes}

HTML attributes provide additional information about elements. They appear inside the opening tag and usually come in \texttt{name="value"} pairs. Attributes help control behavior, appearance, identification, linking, and accessibility of HTML elements.

Below are some of the most commonly used HTML attributes with explanations and examples.

\subsubsection*{1. \texttt{href} Attribute}
Used with the \texttt{<a>} (anchor) tag to define the destination URL of a link.

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<a href="https://www.google.com">Visit Google</a>
\end{lstlisting}

\textbf{Notes:}
\begin{itemize}
    \item Can link to external sites, internal pages, sections within the same page, or email addresses.
    \item Often used with \texttt{target="_blank"} to open in a new tab.
\end{itemize}

\subsubsection*{2. \texttt{src} Attribute}
Stands for "source" and is used to specify the path of media elements like images, videos, or scripts.

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<img src="photo.jpg" alt="My Photo">
\end{lstlisting}

\textbf{Notes:}
\begin{itemize}
    \item Can contain local file paths or URLs.
    \item Required for elements like \texttt{<img>}, \texttt{<audio>}, \texttt{<video>}, \texttt{<iframe>}.
\end{itemize}

\subsubsection*{3. \texttt{alt} Attribute}
Provides alternative text for images. It is displayed when:
\begin{itemize}
    \item the image fails to load,
    \item or for screen readers (improves accessibility).
\end{itemize}

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<img src="logo.png" alt="Company Logo">
\end{lstlisting}

\textbf{Notes:}
\begin{itemize}
    \item Very important for visually impaired users.
    \item Helps SEO by describing images.
\end{itemize}

\subsubsection*{4. \texttt{id} Attribute}
Assigns a unique identifier to an HTML element. Useful for:
\begin{itemize}
    \item styling specific elements with CSS,
    \item targeting elements with JavaScript,
    \item linking to particular sections using anchors.
\end{itemize}

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<p id="intro">This is the introduction paragraph.</p>
\end{lstlisting}

\textbf{Notes:}
\begin{itemize}
    \item Each \texttt{id} must be unique within the page.
    \item Used as \texttt{\#idname} in CSS.
\end{itemize}

\subsubsection*{5. \texttt{class} Attribute}
Used to assign one or more class names to an element. Helpful for:
\begin{itemize}
    \item applying the same style to multiple elements,
    \item grouping elements with shared properties.
\end{itemize}

\textbf{Example:}
\begin{lstlisting}[numbers=none]
<p class="highlight">Important note here.</p>
<p class="highlight">Another highlighted paragraph.</p>
\end{lstlisting}

\textbf{Notes:}
\begin{itemize}
    \item Multiple elements can share the same class.
    \item Multiple classes can be assigned: \texttt{class="box red large"}.
    \item Used as \texttt{.classname} in CSS.
\end{itemize}

\subsubsection*{6. Common Additional Attributes}

\textbf{title:} Adds a tooltip when hovering.
\begin{lstlisting}[numbers=none]
<p title="This is a tooltip">Hover over me!</p>
\end{lstlisting}

\textbf{style:} Adds inline CSS styling.
\begin{lstlisting}[numbers=none]
<p style="color:blue; font-size:18px;">Styled text</p>
\end{lstlisting}

\textbf{target:} Specifies where a link opens.
\begin{lstlisting}[numbers=none]
<a href="page.html" target="_blank">Open in new tab</a>
\end{lstlisting}

\textbf{disabled:} Makes input fields unclickable.
\begin{lstlisting}[numbers=none]
<input type="text" disabled>
\end{lstlisting}

\textbf{placeholder:} Shows hint text inside inputs.
\begin{lstlisting}[numbers=none]
<input type="email" placeholder="Enter your email">
\end{lstlisting}

\textbf{required:} Makes a field mandatory in a form.
\begin{lstlisting}[numbers=none]
<input type="text" required>
\end{lstlisting}

\subsubsection*{Summary}
HTML attributes help control:
\begin{itemize}
    \item linking (\texttt{href})
    \item media loading (\texttt{src}, \texttt{alt})
    \item identification (\texttt{id}, \texttt{class})
    \item styling (\texttt{style})
    \item form behavior (\texttt{disabled}, \texttt{required}, \texttt{placeholder})
\end{itemize}


\subsection{16. Multimedia}

HTML allows embedding multimedia content such as audio and video directly into a webpage using the \texttt{<audio>} and \texttt{<video>} tags. These elements make it easy to play music, sound effects, and videos without requiring external software or plugins.

\subsubsection*{Audio Example}
\begin{lstlisting}[numbers=none]
<audio controls>
  <source src="song.mp3" type="audio/mpeg">
</audio>
\end{lstlisting}

\subsubsection*{Video Example}
\begin{lstlisting}[numbers=none]
<video controls width="400" height="300">
  <source src="video.mp4" type="video/mp4">
</video>
\end{lstlisting}

\subsubsection*{Explanation}

\textbf{1. The \texttt{<audio>} Tag:}  
This tag is used to embed sound files in a webpage. The most common formats supported are MP3, WAV, and OGG.  
\begin{itemize}
  \item \texttt{controls} – displays play, pause, volume, and timeline controls.
  \item \texttt{autoplay} – audio starts playing automatically when the page loads.
  \item \texttt{loop} – repeats the audio continuously.
  \item \texttt{muted} – starts the audio in a muted state.
  \item \texttt{src} – specifies the path to the audio file.
\end{itemize}

\textbf{2. The \texttt{<video>} Tag:}  
This tag is used to embed video files such as MP4, WEBM, or OGG.  
\begin{itemize}
  \item \texttt{controls} – shows controls like play/pause, volume, fullscreen.
  \item \texttt{width} and \texttt{height} – define the size of the video player.
  \item \texttt{poster} – an image that appears before the video starts playing.
  \item \texttt{autoplay} – plays the video automatically on page load.
  \item \texttt{loop} – repeats the video automatically.
  \item \texttt{muted} – starts the video without sound.
\end{itemize}

\textbf{3. The \texttt{<source>} Tag:}  
The \texttt{<source>} tag allows specifying multiple file formats for better browser compatibility. Each \texttt{source} includes:
\begin{itemize}
  \item \texttt{src} – file path.
  \item \texttt{type} – media type such as \texttt{audio/mpeg} or \texttt{video/mp4}.
\end{itemize}

\subsubsection*{Multiple Source Example}
\begin{lstlisting}[numbers=none]
<video controls>
  <source src="movie.mp4" type="video/mp4">
  <source src="movie.ogg" type="video/ogg">
  Your browser does not support the video tag.
</video>
\end{lstlisting}

\textbf{4. Fallback Text:}  
Any text placed between the opening and closing tags of \texttt{<audio>} or \texttt{<video>} will appear only if the browser does not support that element.

\textbf{5. Advantages of HTML5 Multimedia:}
\begin{itemize}
  \item No need for external plugins like Flash.
  \item Works across modern browsers and devices.
  \item Easily controlled using JavaScript.
  \item Supports multiple formats for compatibility.
\end{itemize}


\subsection{17. Iframe}

The \texttt{<iframe>} (Inline Frame) tag is used to embed another HTML page or external website inside the current webpage. It behaves like a small window within your page that can load a completely separate document.

\subsubsection*{Basic Example}
\begin{lstlisting}[numbers=none]
<iframe src="https://www.wikipedia.org" width="500" height="300"></iframe>
\end{lstlisting}

\subsubsection*{Explanation}

\textbf{What an iframe does:}
\begin{itemize}
    \item Allows embedding external websites.
    \item Can display videos, maps, forms, or other web pages.
    \item Works as a separate browsing context inside a webpage.
\end{itemize}

\textbf{Important Attributes:}
\begin{itemize}
    \item \texttt{src} – URL of the webpage you want to display.
    \item \texttt{width} – width of the frame in pixels or percentage.
    \item \texttt{height} – height of the frame in pixels or percentage.
    \item \texttt{title} – accessibility description for screen readers.
    \item \texttt{loading="lazy"} – delays loading until the user scrolls to it.
    \item \texttt{allowfullscreen} – allows fullscreen mode (mostly for videos).
\end{itemize}

\subsubsection*{Example with Additional Attributes}
\begin{lstlisting}[numbers=none]
<iframe 
    src="https://maps.google.com" 
    width="600" 
    height="350" 
    title="Google Maps"
    loading="lazy">
</iframe>
\end{lstlisting}

\subsubsection*{Security Note}
Some websites block being loaded inside an iframe for security reasons.  
This is controlled by headers like:
\begin{itemize}
    \item \texttt{X-Frame-Options}
    \item \texttt{Content-Security-Policy}
\end{itemize}

\subsubsection*{Common Uses of Iframes}
\begin{itemize}
    \item Embedding YouTube videos
    \item Embedding Google Maps
    \item Embedding forms (Google Forms, Typeform)
    \item Showing external web pages inside your site
\end{itemize}


\subsection{18. Semantic Elements}

Semantic elements in HTML clearly describe their meaning both to the browser and the developer. They improve readability, SEO, accessibility, and overall structure of a webpage. Unlike generic containers such as \texttt{<div>}, semantic elements communicate the purpose of the content they wrap.

\subsubsection*{Common Semantic Elements}

\begin{itemize}
    \item \texttt{<header>} – Represents the top section of a webpage or a section. Usually contains the logo, navigation menu, or page title.
    \item \texttt{<nav>} – Defines a navigation area containing links to other sections or pages.
    \item \texttt{<section>} – Represents a thematic grouping of content, such as chapters or major content blocks.
    \item \texttt{<article>} – Represents independent, self-contained content such as blog posts, news articles, or cards.
    \item \texttt{<aside>} – Used for side content like advertisements, sidebars, or related links.
    \item \texttt{<footer>} – Represents the bottom section of a webpage or a section. Usually contains copyright, contact information, or links.
\end{itemize}

\subsubsection*{Benefits of Semantic HTML}

\begin{itemize}
    \item \textbf{Improved SEO:} Search engines better understand page structure.
    \item \textbf{Accessibility:} Screen readers can navigate content more effectively.
    \item \textbf{Cleaner Code:} Provides meaningful structure instead of using only \texttt{<div>} elements.
    \item \textbf{Standardization:} Follows modern HTML5 guidelines.
\end{itemize}

\subsubsection*{Example of Semantic Structure}
\begin{lstlisting}[numbers=none]
<header>
  <h1>My Portfolio</h1>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#projects">Projects</a>
</nav>

<section>
  <h2>About Me</h2>
  <p>Welcome to my portfolio website!</p>
</section>

<article>
  <h3>Project 1</h3>
  <p>This is a detailed description of my first project.</p>
</article>

<aside>
  <p>Related Links or Ads</p>
</aside>

<footer>
  <p>© 2025 Sweedal Pinto. All rights reserved.</p>
</footer>
\end{lstlisting}

\subsubsection*{When to Use Semantic Elements}

\begin{itemize}
    \item Use \texttt{<header>} and \texttt{<footer>} for the top and bottom of pages or sections.
    \item Use \texttt{<nav>} only for major navigation menus.
    \item Use \texttt{<section>} to group related content.
    \item Use \texttt{<article>} for independent pieces of information.
    \item Use \texttt{<aside>} for side notes or extra details.
\end{itemize}

\subsubsection*{Non-Semantic vs Semantic Example}

\textbf{Non-semantic:}
\begin{lstlisting}[numbers=none]
<div id="header"></div>
<div class="nav"></div>
<div id="content"></div>
<div class="footer"></div>
\end{lstlisting}

\textbf{Semantic:}
\begin{lstlisting}[numbers=none]
<header></header>
<nav></nav>
<section></section>
<footer></footer>
\end{lstlisting}


\subsection{19. HTML Entities}

HTML entities are special codes used to display characters that have reserved meaning in HTML or cannot be typed directly on the keyboard. They ensure that symbols, reserved characters, and special icons display correctly on a webpage.

\subsubsection*{Common HTML Entities}

\begin{itemize}
    \item \texttt{\&lt;} – Displays the less-than symbol (\texttt{<})
    \item \texttt{\&gt;} – Displays the greater-than symbol (\texttt{>})
    \item \texttt{\&amp;} – Displays the ampersand character (\texttt{\&})
    \item \texttt{\&quot;} – Displays a double-quote (\texttt{"})
    \item \texttt{\&apos;} – Displays a single-quote (\texttt{'})
    \item \texttt{\&nbsp;} – Non-breaking space (extra space that does not collapse)
\end{itemize}

\subsubsection*{Why HTML Entities Are Needed}

Some characters cannot be used directly in HTML because they interfere with the structure of the code.  
For example:

\begin{itemize}
    \item \texttt{<} and \texttt{>} are interpreted as HTML tags.
    \item \texttt{\&} is used to begin entity declarations.
    \item Extra spaces are ignored unless replaced with \texttt{\&nbsp;}.
\end{itemize}

HTML entities allow these characters to be displayed safely as text.

\subsubsection*{Example Usage}
\begin{lstlisting}[numbers=none]
<p>2 &lt; 5 and 10 &gt; 3</p>
<p>Use &amp; to write an ampersand.</p>
<p>He said &quot;Hello&quot; to me.</p>
<p>Sweedal&apos;s notebook.</p>
\end{lstlisting}

\subsubsection*{Special Symbols with Entities}

HTML entities can also display symbols like:

\begin{itemize}
    \item \texttt{\&copy;} – © Copyright
    \item \texttt{\&reg;} – ® Registered trademark
    \item \texttt{\&hearts;} – ♥ Heart symbol
    \item \texttt{\&euro;} – € Euro currency
    \item \texttt{\&infin;} – ∞ Infinity symbol
\end{itemize}

\subsubsection*{Example of Special Symbols}
\begin{lstlisting}[numbers=none]
<p>&copy; 2025 Sweedal Pinto</p>
<p>I &hearts; HTML</p>
<p>Price: 50 &euro;</p>
\end{lstlisting}

\subsubsection*{When to Use HTML Entities}

\begin{itemize}
    \item When writing code examples inside HTML.
    \item When displaying mathematical symbols.
    \item When including special symbols (©, ™, heart, etc.).
    \item When showing multiple spaces in text.
    \item When displaying characters reserved for HTML structure.
\end{itemize}


\subsection{20. HTML5 New Features}

HTML5 introduced several powerful features that improved structure, multimedia support, graphics, storage, and form handling. These features help developers build modern, interactive, and responsive web applications without relying heavily on external plugins.

\subsubsection*{1. Canvas Element}
The \texttt{<canvas>} element allows drawing graphics directly on the webpage using JavaScript. It is commonly used for animations, charts, games, and visual effects. It provides a drawable region on the page where shapes, images, and custom graphics can be rendered.

\begin{lstlisting}[numbers=none]
<canvas id="myCanvas" width="200" height="100"></canvas>
\end{lstlisting}

JavaScript is required to draw something on the canvas.

\subsubsection*{2. SVG (Scalable Vector Graphics)}
SVG is used to create vector-based graphics that scale without losing quality. Unlike raster images, SVG images remain sharp at any resolution, making them ideal for logos, charts, icons, and illustrations.

\begin{lstlisting}[numbers=none]
<svg width="100" height="100">
  <circle cx="50" cy="50" r="40" stroke="blue" fill="yellow" />
</svg>
\end{lstlisting}

\subsubsection*{3. New Semantic Tags}
HTML5 introduced semantic elements that define the meaning and structure of different parts of a webpage, improving readability, SEO, and accessibility.

\begin{itemize}
  \item \texttt{<header>} – Represents the top section or introductory content
  \item \texttt{<nav>} – Contains navigation links
  \item \texttt{<section>} – Represents a section of related content
  \item \texttt{<article>} – Independent piece of content like a post or article
  \item \texttt{<aside>} – Sidebar or additional information
  \item \texttt{<footer>} – Bottom section with credits, links, or copyright info
\end{itemize}

These reduce the use of generic \texttt{<div>} tags and provide more meaningful page structure.

\subsubsection*{4. New Input Types}
HTML5 introduced new form input types that improve user experience and provide built-in validation.

\begin{itemize}
  \item \texttt{email} – Checks proper email format
  \item \texttt{date} – Opens a date picker
  \item \texttt{number} – Allows numeric input with arrows
  \item \texttt{range} – Displays a slider input
  \item \texttt{color} – Opens a color picker
  \item \texttt{url} – Validates correct URL format
  \item \texttt{tel} – For telephone number input
\end{itemize}

Example:

\begin{lstlisting}[numbers=none]
<input type="email" placeholder="Enter your email">
\end{lstlisting}

\subsubsection*{5. Local Storage and Session Storage}
HTML5 provides browser-based storage mechanisms that allow web applications to store data on the user's device.

\textbf{Local Storage}
\begin{itemize}
  \item Stores data permanently (until manually cleared)
  \item Capacity: around 5--10 MB
  \item Ideal for themes, preferences, login state, game progress
\end{itemize}

\textbf{Session Storage}
\begin{itemize}
  \item Stores data only for the current browser tab
  \item Ideal for temporary session-based information
\end{itemize}

Example (JavaScript):

\begin{lstlisting}[numbers=none]
localStorage.setItem("username", "Sweedal");
\end{lstlisting}

\subsubsection*{6. Audio and Video Support}
HTML5 allows embedding multimedia without depending on external plugins like Flash. Both audio and video tags support controls such as play, pause, and volume.

\begin{lstlisting}[numbers=none]
<video controls>
  <source src="video.mp4" type="video/mp4">
</video>
\end{lstlisting}

\subsubsection*{7. Geolocation API}
HTML5 includes geolocation features (accessed via JavaScript) that allow obtaining the user's geographic location, with permission.

\begin{lstlisting}[numbers=none]
navigator.geolocation.getCurrentPosition(successFunction);
\end{lstlisting}

\subsubsection*{8. Drag and Drop API}
HTML5 allows dragging and dropping elements without additional JavaScript libraries.

\begin{lstlisting}[numbers=none]
<div draggable="true">Drag me</div>
\end{lstlisting}




\subsection{21. Inline vs Block Elements}

\textbf{Block-level Elements:}  
Block elements always start on a new line and stretch to take up the full available width of their parent container (unless a width is specified). They naturally create a block or “box” around their content. Browsers place a line break \textit{before and after} these elements.

\begin{itemize}
    \item Common block elements: \texttt{<div>}, \texttt{<p>}, \texttt{<h1>}--\texttt{<h6>}, \texttt{<section>}, \texttt{<article>}, \texttt{<header>}, \texttt{<footer>}, \texttt{<ul>}, \texttt{<li>}.
    \item Block elements can contain both inline and other block elements.
    \item They are mainly used to structure the layout of a webpage.
\end{itemize}

\textbf{Inline Elements:}  
Inline elements do \textbf{not} start on a new line. They only take up as much width as necessary for their content. They flow along with surrounding text and do not cause a line break unless manually added with \texttt{<br>}.

\begin{itemize}
    \item Common inline elements: \texttt{<span>}, \texttt{<a>}, \texttt{<b>}, \texttt{<i>}, \texttt{<strong>}, \texttt{<em>}, \texttt{<img>}.
    \item Inline elements cannot contain block elements (only other inline elements).
    \item They are mainly used for styling or formatting part of a text.
\end{itemize}

\textbf{Key Differences:}
\begin{itemize}
    \item Block elements create structural layout; inline elements format text within a line.
    \item Block elements occupy the full width; inline elements occupy only required width.
    \item Block elements always start on a new line; inline elements do not.
\end{itemize}

\textbf{Example:}

\begin{lstlisting}[numbers=none]
<!-- Block elements -->
<div>This is a block element.</div>
<p>This paragraph is also a block element.</p>

<!-- Inline elements -->
<span>This is inline</span>
<strong>Bold text inline</strong>
<a href="#">Link inline</a>
\end{lstlisting}



\subsection{22. Meta Tags}

Meta tags provide important metadata about an HTML document. They are placed inside the \texttt{<head>} section and are not displayed on the webpage. Instead, they help browsers, search engines, and other services understand the page better.

\textbf{Common Purposes of Meta Tags:}
\begin{itemize}
\item Define character encoding.
\item Provide information for SEO (Search Engine Optimization).
\item Specify author details.
\item Control how content is displayed on different devices.
\item Provide instructions for browsers or crawlers.
\end{itemize}

\textbf{Examples Explained:}

\begin{lstlisting}[numbers=none]
<meta charset="UTF-8">
\end{lstlisting}

\textbf{Explanation:}
Specifies the character encoding format of the webpage as UTF-8.
UTF-8 supports almost all characters, including English, symbols, emojis, and many international languages.
Without setting this, some characters might not display correctly.

\begin{lstlisting}[numbers=none]
<meta name="description" content="Learn HTML easily">
\end{lstlisting}

\textbf{Explanation:}
This meta tag gives a short description of the webpage.
Search engines like Google display this description under the page title in search results, so it plays a major role in SEO and user click-through rates.

\begin{lstlisting}[numbers=none]
<meta name="author" content="Sweedal Pinto">
\end{lstlisting}

\textbf{Explanation:}
Specifies the author of the webpage.
It is not visible to visitors but is useful for documentation and search engines.

\textbf{More Useful Meta Tags:}

\textbf{Viewport Tag (for mobile responsiveness):}
\begin{lstlisting}[numbers=none]
<meta name="viewport" content="width=device-width, initial-scale=1.0">
\end{lstlisting}
Ensures the website adjusts properly on mobile and tablet screens.

\textbf{Keywords Tag (for SEO):}
\begin{lstlisting}[numbers=none]
<meta name="keywords" content="HTML, web design, tutorial">
\end{lstlisting}

\textbf{Refresh/Redirect Tag:}
\begin{lstlisting}[numbers=none]
<meta http-equiv="refresh" content="5">
\end{lstlisting}
Refreshes the page every 5 seconds.

\textbf{Charset, author, description, and viewport meta tags are the most important in modern HTML.}

\subsection{23. Internal/External Links and Anchors}

Links (created using the \texttt{<a>} tag) allow users to navigate between pages, sections within the same page, or even trigger email and phone actions. They are one of the most important parts of HTML.

\textbf{Types of Links:}
\begin{itemize}
\item \textbf{External Links} – Navigate to another website.
\item \textbf{Internal Links} – Navigate to another page within the same website.
\item \textbf{Anchor Links (Page Jumps)} – Jump to a specific section on the same page.
\item \textbf{Email and Phone Links} – Open email app or dialer.
\end{itemize}

\subsection*{1. External Links}
These links take the user to a different website.

\begin{lstlisting}[numbers=none]
<a href="https://www.google.com" target="_blank">Visit Google</a>
\end{lstlisting}

\textbf{Explanation:}
\begin{itemize}
\item \texttt{href} – destination URL.
\item \texttt{target="_blank"} – opens the link in a new tab.
\end{itemize}

\subsection*{2. Internal Links}
These links take you to another page within the same website.

\begin{lstlisting}[numbers=none]
<a href="contact.html">Go to Contact Page</a>
\end{lstlisting}

Useful for websites with multiple pages (Home, About, Services, etc.).

\subsection*{3. Anchor Links (Jump Within Same Page)}

These links move the user to a specific part of the same page using IDs.

\begin{lstlisting}[numbers=none]
<a href="#section2">Go to Section 2</a>

<h2 id="section2">This is Section 2</h2> \end{lstlisting}

\textbf{How it works:}
\begin{itemize}
\item The \texttt{href} uses # followed by a section ID.
\item The element must have a matching \texttt{id} attribute.
\end{itemize}

\subsection*{4. Back to Top Link}

\begin{lstlisting}[numbers=none]
<a href="#top">Back to Top</a>

<h1 id="top">My Webpage</h1> \end{lstlisting}

\subsection*{5. Email Link}

\begin{lstlisting}[numbers=none]
<a href="mailto:sweedal@example.com">Send Email</a>
\end{lstlisting}

Clicking this opens the user's email app.

\subsection*{6. Phone Link}

\begin{lstlisting}[numbers=none]
<a href="tel:+919876543210">Call Now</a>
\end{lstlisting}

Useful on mobile-friendly websites.

\subsection*{7. Download Link}

\begin{lstlisting}[numbers=none]
<a href="files/resume.pdf" download>Download Resume</a>
\end{lstlisting}

Automatically downloads the file when clicked.

\subsection*{8. Open Link in Same Tab vs New Tab}

\textbf{Same tab (default):}
\begin{lstlisting}[numbers=none]
<a href="about.html">About Us</a>
\end{lstlisting}

\textbf{New tab:}
\begin{lstlisting}[numbers=none]
<a href="about.html" target="_blank">About Us</a>
\end{lstlisting}

\subsection{24. Table with Caption, Rowspan, Colspan}

HTML tables allow you to structure data in rows and columns. With attributes like \texttt{rowspan} and \texttt{colspan}, you can merge cells to create more complex table layouts. Adding a caption provides a title for the table.

\textbf{Key Table Elements:}

\begin{itemize}
\item \texttt{<table>} – defines the table.
\item \texttt{<caption>} – gives a title to the table.
\item \texttt{<tr>} – table row.
\item \texttt{<th>} – header cell (bold + centered by default).
\item \texttt{<td>} – data cell.
\end{itemize}

\textbf{Important Attributes:}

\begin{itemize}
\item \texttt{rowspan="n"} – merges cells vertically across \textit{n} rows.
\item \texttt{colspan="n"} – merges cells horizontally across \textit{n} columns.
\item \texttt{border="1"} – applies a simple border (mainly for learning/demo; not used in modern CSS styling).
\end{itemize}

\textbf{Example with Caption, Rowspan, and Colspan:}

\begin{lstlisting}[numbers=none]

<table border="1"> <caption>Student Details</caption> <tr> <th rowspan="2">Name</th> <th colspan="2">Marks</th> </tr> <tr> <th>Math</th> <th>Science</th> </tr> <tr> <td>Sweedal</td> <td>85</td> <td>90</td> </tr> </table> \end{lstlisting}

\textbf{Explanation:}

\begin{itemize}
\item The \texttt{caption} appears at the top of the table and describes the content.
\item \texttt{rowspan="2"} on the “Name” header merges two rows vertically so the name column spans the height of two header rows.
\item \texttt{colspan="2"} on “Marks” merges two columns horizontally, grouping Math and Science together under a single heading.
\end{itemize}

\textbf{Another Example (More Complex):}

\begin{lstlisting}[numbers=none]

<table border="1"> <caption>Employee Work Report</caption> <tr> <th rowspan="2">Employee</th> <th colspan="3">Hours Worked</th> </tr> <tr> <th>Mon</th> <th>Tue</th> <th>Wed</th> </tr> <tr> <td>Manohar</td> <td>8</td> <td>7</td> <td>9</td> </tr> <tr> <td>Sweedal</td> <td>6</td> <td>8</td> <td>7</td> </tr> </table> \end{lstlisting}

\textbf{What This Demonstrates:}

\begin{itemize}
\item How table captions improve clarity.
\item How vertical merging (rowspan) organizes categories.
\item How horizontal merging (colspan) groups related columns.
\item How headers create structured and readable tables.
\end{itemize}

\subsection{25. Form with Dropdown and Textarea}

HTML forms allow users to input data that can be submitted to a server. Two commonly used form controls are dropdown menus and textareas, which help collect structured and unstructured user input.

\textbf{1. Dropdown Menu (\texttt{<select>} + \texttt{<option>})}

A dropdown menu lets users select one option from a list.
Key points:

\begin{itemize}
\item \texttt{<select>} defines the dropdown menu.
\item \texttt{<option>} defines each selectable item.
\item Only one option can be selected by default unless \texttt{multiple} is added.
\item Helpful for predefined choices like country, gender, category, etc.
\end{itemize}

Example use cases:
\begin{itemize}
\item Choosing a country
\item Selecting a department
\item Picking a product size
\end{itemize}

\textbf{2. Textarea (\texttt{<textarea>})}

A textarea is used to collect multi-line text, such as:

\begin{itemize}
\item feedback
\item comments
\item descriptions
\item messages
\end{itemize}

Key properties:
\begin{itemize}
\item \texttt{rows} – number of visible lines.
\item \texttt{cols} – width of the textarea based on character count.
\item Unlike input fields, textarea is resizable by default (can be disabled with CSS).
\end{itemize}

\textbf{Full Example (Numbers Removed):}

\begin{lstlisting}[numbers=none]

<form> <label>Country:</label> <select> <option>India</option> <option>USA</option> <option>UK</option> <option>Canada</option> </select>

<br><br>

<label>Feedback:</label>

<textarea rows="4" cols="30" placeholder="Write your feedback here..."></textarea>

<br><br>

<button type="submit">Submit</button>

</form> \end{lstlisting}

\textbf{Explanation of the Example:}

\begin{itemize}
\item The dropdown allows the user to choose a country.
\item The textarea collects multi-line feedback.
\item \texttt{placeholder} gives a hint for what to write.
\item The submit button sends the form data (when connected to a backend).
\end{itemize}

\clearpage
% ---------------- Project: Simple Portfolio Website (HTML only) ----------------
\section*{2. Project — Simple Portfolio Website (HTML only)}
\addcontentsline{toc}{section}{2. Project — Simple Portfolio Website (HTML only)}


This project is a clean, beginner-friendly portfolio website built using only HTML. It demonstrates understanding of page structure, semantic HTML elements, linking, navigation, and basic layout.

\subsection{Project Structure }
\begin{verbatim}
portfolio/
  index.html
  images/
    avatar.jpg
\end{verbatim}

\subsection{Detailed Explanation}

\textbf{1. Header Section}  
Contains your name and a short tagline. Uses \texttt{<header>}, \texttt{<h1>}, and \texttt{<p>}.

\textbf{2. Navigation Bar}  
Uses anchor links to jump to sections of the same page using \texttt{href="#id"}.

\textbf{3. About Section}  
Includes an introduction and optional profile image using \texttt{<img>}.

\textbf{4. Projects Section}  
Displays projects using \texttt{<section>} and \texttt{<article>} tags.

\textbf{5. Contact Section}  
Shows clickable email using \texttt{mailto:}.

\textbf{6. Footer Section}  
Contains copyright text.

\subsection{index.html }
\begin{lstlisting}[numbers=none]
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="author" content="Sweedal Pinto">
  <meta name="description" content="Portfolio website of Sweedal Pinto">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sweedal Pinto — Portfolio</title>
</head>

<body>

  <!-- HEADER SECTION -->
  <header>
    <h1>Sweedal Pinto</h1>
    <p>Web Developer | HTML Enthusiast | Learner</p>
  </header>

  <!-- NAVIGATION -->
  <nav>
    <a href="#about">About</a> |
    <a href="#projects">Projects</a> |
    <a href="#contact">Contact</a>
  </nav>

  <!-- ABOUT SECTION -->
  <section id="about">
    <h2>About Me</h2>

    <img src="images/avatar.jpg" alt="Profile picture" width="150">

    <p>Hello! I'm Sweedal, a beginner web developer learning to build simple and clean websites using HTML. This portfolio shows my understanding of HTML structure and semantic elements.</p>
  </section>

  <!-- PROJECTS SECTION -->
  <section id="projects">
    <h2>Projects</h2>

    <article>
      <h3>Simple Portfolio Website</h3>
      <p>A basic portfolio designed using only HTML. Includes About, Projects, and Contact sections.</p>
    </article>

    <article>
      <h3>Blog Page Layout (HTML)</h3>
      <p>A simple blog layout demonstrating articles, headers, and semantic structuring.</p>
    </article>

  </section>

  <!-- CONTACT SECTION -->
  <section id="contact">
    <h2>Contact</h2>
    <p>Email: <a href="mailto:youremail@example.com">youremail@example.com</a></p>
    <p>Location: Bengaluru, India</p>
  </section>

  <!-- FOOTER -->
  <footer>
    <p>© 2025 Sweedal Pinto — All Rights Reserved</p>
  </footer>

</body>
</html>
\end{lstlisting}

% ---------------- Project Images (Stacked, Bigger) ----------------
\begin{center}
    \includegraphics[width=0.85\textwidth]{portfolio_preview.png}

    \textbf{Figure1:} Preview of the Simple Portfolio Website

    \vspace{0.5cm}

    \includegraphics[width=0.85\textwidth]{portfolio_screenshot.png}

    \textbf{Figure2:} Another Screenshot from the Portfolio Website
\end{center}

\vspace{0.5cm} % space before conclusion

% ---------------- Conclusion ----------------

\section*{3. Conclusion: HTML Learning Journey}
\addcontentsline{toc}{section}{3. Conclusion: HTML Learning Journey}

This document presented a structured overview of core HTML concepts and demonstrated their application through a simple portfolio project. By exploring HTML, you have gained an understanding of how web pages are structured, including the proper use of semantic tags, headings, paragraphs, lists, links, images, tables, forms, and multimedia elements.

Through hands-on practice, you learned to:

\begin{itemize}
    \item Structure content logically using \textbf{semantic HTML} elements such as \texttt{<header>}, \texttt{<footer>}, \texttt{<section>}, and \texttt{<article>}.
    \item Create hyperlinks and navigation using \texttt{<a>} tags and anchor links.
    \item Display and style images effectively with the \texttt{<img>} tag and attributes.
    \item Organize tabular data using \texttt{<table>}, \texttt{<tr>}, \texttt{<th>}, and \texttt{<td>} elements.
    \item Build interactive forms with \texttt{<form>}, \texttt{<input>}, \texttt{<textarea>}, \texttt{<select>}, and buttons for user input.
    \item Use attributes, meta tags, and document metadata to improve accessibility, SEO, and responsiveness.
\end{itemize}

Mastering HTML forms the essential foundation for web development. With this knowledge, you can confidently integrate CSS to enhance layout and design, and JavaScript to add interactivity and dynamic behavior to web pages. Regular practice and projects like the portfolio showcased here will reinforce your skills, preparing you for more advanced topics such as responsive design, front-end frameworks (React, Angular, or Vue), and web accessibility standards.

In summary, learning HTML equips you with the ability to create structured, semantic, and user-friendly web pages. By combining theory with practical implementation, you are building the fundamental skills required to progress toward professional web development and create websites that are both functional and visually appealing. This portfolio is just the beginning of your journey in the ever-evolving world of web technologies.










\bigskip
\noindent 

\end{document}


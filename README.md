# CAC Foundation website

This is a static website. Open `index.html` in a browser to preview it.

## Updating the website

Most of the content is intentionally kept in one file: `content.js`. Open it in a text editor (Notepad, VS Code, etc.) and edit the matching section of the `SITE` object. Save the file and refresh the website.

- `story`, `milestones`, and `gallery`: founder story, timeline, and About Us photo captions.
- `programs` and `workshops`: club components, fairs, tours, workshops, and program descriptions.
- `events`: upcoming events. Add one object per event, for example:

```js
{ title: "College & Career Fair", date: "October 18, 2027", time: "9:00 AM–1:00 PM", type: "COLLEGE FAIR", location: "School campus", description: "Meet college and career representatives.", signup: "https://your-signup-link.example" }
```

- `resources`: grade 9–12 checklists, community-service photos and organization links, scholarships, and trusted resources.
- `ibGoldenScholars`, `aaSequenceCommon`, and `aaPathways`: IB Golden Scholars program information and all four AA course sequences summarized from the supplied handbook. Confirm course availability, credits, and requirements with the school/MDC counselor.
- `generalResources` and `links`: general resource topics and trusted external links.
- `media`: homepage and Programs & Events photo/video/Reel cards. Example entries:

```js
{ title: "College Fair Recap", type: "video", src: "https://www.instagram.com/reel/REEL_ID/", caption: "Highlights from our annual fair." }
{ title: "Campus Visit", type: "photo", src: "https://your-public-image-url.example/photo.jpg", caption: "CAC students on a campus visit." }
```

For Instagram, use a public Reel or post URL. YouTube embeds should use an embed URL (`https://www.youtube.com/embed/VIDEO_ID`). Direct video files can use `type: "video"` and a public `.mp4` URL. Publicly hosted images should use a direct image URL. Some platforms may restrict embedding or require visitors to accept cookies.

- `testimonials`: add student experiences only with permission. Do not invent quotes; label paraphrased stories accurately.
- `acceptances`: add confirmed college destinations with counts, a class year, DDCUS graduation context, and a school logo URL. The current Class of 2026 entries are displayed without student names:

```js
{ college: "Example University", count: 1, classYear: "Class of 2028", school: "Downtown Doral Charter Upper School (DDCUS)", logo: "https://logo.clearbit.com/example.edu" }
```

Do not publish private student details, application information, or photos without permission.

The founder story identifies Bianca Verri, co-founder Alyssa Neuber, and Gabriela Guerra, who served as vice president throughout their four years at DDCUS. It describes their graduation, passing leadership to the next generation, and Bianca’s work to grow CAC into a foundation.

## Forms and important limitations

The **Start a Chapter** request form and **Chapter Updates** form open the visitor's default email app with a pre-addressed email to `collegeadvisoryfoundation@gmail.com`. The visitor must press Send. For chapter updates, they can attach approved photos/flyers in their email before sending.

Because this version is a static website, it does not store form submissions in a database, upload attachments, or provide a private admin dashboard. Events, program descriptions, resources, media, testimonials, and acceptances are edited in `content.js`, then the updated website files must be uploaded to the hosting provider. To collect submissions automatically on the website or edit content through a secure online dashboard, connect a form/CMS service and configure it before publishing.

## Photos

The `photos/` folder includes Bianca’s founder portrait, six college-related event photos, and community-service photos extracted from the supplied presentation. The event photos appear in the About Us gallery and homepage/Programs cards; community-service photos appear in Resources.

To add or replace photos yourself, put approved image files in `photos/` and update their relative paths in the `SITE.photos` or `SITE.media` settings in `content.js`. Update the matching gallery title or media caption there too. For example:

```js
photos: {
  founder: "photos/bianca.jpg",
  gallery: [
    "photos/first-meeting.jpg",
    "",
    "",
    "",
    "",
    ""
  ]
}
```

The `gallery` paths match the gallery captions in order; leave an entry empty to keep that space as a placeholder. Use the same `photos/filename.jpg` format for the founder photo. Supported browser image formats such as JPG, PNG, and WebP work. Keep each image in the `photos` folder when publishing the site. Only publish photos you have permission to share, especially when students are identifiable; never upload confidential student records.

## Publishing

Upload the contents of this folder to your website host. The site is not online just because it opens locally. Test all links, forms, video embeds, and mobile navigation after publishing.

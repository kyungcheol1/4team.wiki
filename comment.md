view.js
```js
const createreply = document.querySelector("#reply > input");
const comments = document.querySelector("#comments");

const query = window.location.search;
const pageNum = query.split("=")[1];

const viewReply = ({ writer, content, registerDate }) => {
  return `
    <li>
        <span class="reWriter">${writer}</span>
        <span class="reContent">${content}</span>
        <span class="reDate">${registerDate}</span>
    </li>
    `;
};

const replyList = async () => {
  const reply = await fetch(`http://localhost:3000/board/view/reply?index=${pageNum}`)
    .then((res) => res.json())
    .then((response) => response);
  for (let i = 0; i < reply.length; i++) {
    const comment = { writer: reply[i].writer, content: reply[i].content, registerDate: reply[i].registerDate };
    const child = viewReply(comment);
    comments.innerHTML += child;
  }
};

replyList();

const enterHandler = async (e) => {
  if (e.key === "Enter") {
    e.preventDefault();
    const data = { content: createreply.value };

    const result = await fetch(`http://localhost:3000/board/view/reply?index=${pageNum}`, {
      method: "POST",
      headers: {
        Accept: "application/json",
        "Content-Type": "application/json;charset=utf-8",
      },
      body: JSON.stringify(data),
    })
      .then((res) => res.json())
      .then((response) => response);
    comments.innerHTML += viewReply(result);
    createreply.value = "";
  }
};

createreply.addEventListener("keydown", enterHandler);

```
board.route.js
```js
router.get("/view/reply", boardcontroller.getreply);
router.post("/view/reply", boardcontroller.postreply);
```
board.controller.js
```js
exports.getreply = async (req, res) => {
  const idx = req.query.index;
  const reply = await service.reply(idx);
  res.json(reply);
};

exports.postreply = async (req, res) => {
  const reply = req.body;
  const writer = req.cookies;
  const pageidx = req.query.index;
  const result = await service.replylist(reply, writer, pageidx);
  res.json(result);
};

```
board.service.js
```js
exports.reply = async (pageidx) => {
  const result = await repository.replyAll(pageidx);
  return result;
};

exports.replylist = async (reply, writer, pageidx) => {
  const result = await repository.insertreply(reply, writer, pageidx);
  return result;
};
```
board.repository.js
```js
exports.replyAll = async (pageidx) => {
  const [list] = await pool.query(`SELECT idx, content, writer, postingNum, date_format (registerDate,'%y-%m-%d %h:%i') as registerDate FROM reply WHERE postingNum=${pageidx}`);
  return list;
};

exports.insertreply = async (reply, writer, pageidx) => {
  const [response] = await pool.query(`INSERT INTO reply(content, writer, postingNum) value("${reply.content}","${writer.id}","${pageidx}")`);
  const [[result]] = await pool.query(`SELECT writer, content, date_format (registerDate,'%y-%m-%d %h:%i') as registerDate FROM reply WHERE idx=${response.insertId}`);
  return result;
};
```



view.js
```js
const cretereply = document.querySelector("#reply > input");
const comments = document.querySelector("#comments");
const commentinput = document.querySelector("#commentinput");
const query = window.location.search;
const idx = query.split("=")[1];

cretereply.addEventListener("keypress", async (e) => {
    if (e.code === "Enter") {
        // if (e.isComposing) return;
        const message = {
            content: cretereply.value,
        };
        const respone = await fetch(`http://localhost:3000/board/view/reply?index=${idx}`, {
            method: "POST",
            headers: {
                Accept: "application/json",
                "Content-Type": "application/json;charset=utf-8",
            },
            body: JSON.stringify(message),
        });
        const reply = await respone.json();
        const comment = { writer: reply.writer, content: reply.content, registerDate: reply.registerDate };
        const child = viewReply(comment);
        comments.innerHTML += child;
        commentinput.value = "";
    } else {
        return;
    }
});

const viewReply = ({ writer, content, registerDate }) => {
    return `
    <li>
        <span id="reWriter">${writer}</span>
        <span id="reContent">${content}</span>
        <span id="reDate">${registerDate}</span>
    </li>
    `;
};


```

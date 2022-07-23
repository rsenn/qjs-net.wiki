onHttp(, resp) {
  for await(let chunk of await req.body)
    os.write(1, chunk);
}